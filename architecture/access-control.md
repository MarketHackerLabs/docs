# Контроль доступа

## Принцип

Права принадлежат **пользователю**, а не организации. Для Manager Portal
владение и членство устроены так:

1. **Владение организацией** (`Organization.owner_id`) — кто управляет
   организацией, кабинетами и командой.
2. **Явные гранты на кабинет** (`member_access` + **роли доступа MP**) — что
   видит участник в кабинете маркетплейса (разделы и capabilities). См.
   [Роли доступа к кабинетам MP](./wb-access-roles.md).
3. **Тариф пользователя/организации** (billing features) — какие функции
   продукта доступны.

Организации не «переключаются» и не хранятся в сессии — это просто список
ресурсов, которыми владеет или в которых состоит пользователь. У одного
пользователя может быть сколько угодно организаций, в каждой — свои кабинеты
маркетплейсов; всё это разрешается на бэкенде по `org_id`/`account_id` из URL
при каждом запросе, а не по «текущему контексту» в токене.

```mermaid
flowchart TB
    USER[User]

    subgraph OWN [Владение]
        OWNER["Organization.owner_id == user.id\n→ полный контроль над org"]
    end

    subgraph MEMBER [Членство]
        MEM["Membership\n→ пользователь виден в команде org"]
    end

    subgraph GRANT [Явные гранты]
        ACC["UserMarketplaceAccount\n→ доступ к конкретному кабинету MP"]
        SEC["UserMarketplaceSectionAccess\n→ доступ к разделу кабинета (read/write)"]
    end

    subgraph PLAN [Тариф]
        MP_FEATURE["billing_plans.features: team_management\n→ доступен ли manager-portal организации"]
        ST_FEATURE["billing_plans.features: search_tags\n→ доступны ли поисковые запросы WB пользователю"]
        EXT_FEATURE["billing_plans.features: browser_extension\n→ личный план ∪ org seat"]
    end

    USER --> OWN
    USER --> MEMBER
    MEM --> GRANT
    OWN -.->|неявно, без грантов| ACC
```

---

## Владение организацией

`Organization.owner_id` — единственный источник истины о том, кто управляет
организацией. Владелец:

- создаёт, переименовывает и удаляет организацию;
- создаёт и удаляет кабинеты маркетплейсов;
- приглашает и удаляет участников;
- управляет доступом участников к кабинетам и разделам.

Это не «роль» и не запись в таблице прав — просто сравнение
`organization.owner_id == user.id`. Проверка централизована в
`OrganizationAccess` (`markethacker.modules.organizations.application.access`):

```python
class OrganizationAccess:
    async def is_owner(self, user_id: uuid.UUID, org_id: uuid.UUID) -> bool: ...
    async def is_member(self, user_id: uuid.UUID, org_id: uuid.UUID) -> bool: ...
    async def assert_owner(self, user_id: uuid.UUID, org_id: uuid.UUID) -> Organization: ...
    async def assert_member(self, user_id: uuid.UUID, org_id: uuid.UUID) -> None: ...
```

Никакого способа передать «владение» частично (например, только биллинг или
только команду) не предусмотрено намеренно — если нужен ограниченный доступ,
это делается через member-access гранты (см. ниже), а не через ослабление
владения.

### Членство (Membership)

`Membership` фиксирует факт, что пользователь состоит в команде организации —
он появляется в списке участников (`GET /organizations/{id}/members`) и может
принимать приглашения. Само по себе членство **не даёт никаких прав**: ни на
управление организацией, ни на доступ к кабинетам. Это сознательный
deny-by-default — фактические возможности участника задаются исключительно
явными грантами.

---

## Доступ к кабинетам маркетплейсов

Участник (не владелец) получает доступ к конкретному кабинету и его разделам
только через явные записи, которые выдаёт владелец. Подробности модели,
таблиц (`UserMarketplaceAccount`, `UserMarketplaceSectionAccess`) и enforcement
в WB Gateway — в [Модели доступа к кабинетам MP](./marketplace-access-model.md).

Важно: даже владелец организации получает доступ к своим кабинетам через те
же самые грант-таблицы — просто гранты выдаются ему автоматически в момент
создания кабинета (`MemberAccessService.grant_creator_access`), а не потому,
что владение org даёт какой-то отдельный «обход» в коде проверки доступа к
кабинетам. Единообразие модели важнее, чем экономия одной проверки.

---

## Тариф как гейт для функций (billing features)

Некоторые возможности продукта не являются правом конкретного пользователя —
это фича тарифа. Такие проверки живут в `web/billing_limits.py`, `web/manager_portal_features.py`
и `web/extension_features.py`, а не в системе прав:

| Фича (значение в БД) | Что открывает | Чей тариф проверяется | Зависимость |
|---|---|---|---|
| `team_management` (`MANAGER_PORTAL`) | Manager-portal целиком: команда, приглашения, кабинеты MP, WB Gateway | тариф **владельца организации** (`grant_scope=org`) | `require_manager_portal` |
| `search_tags` (`SEARCH_TAGS`) | Поисковые запросы WB (`/search-tags/queries`, `/monthly`, `/frequency-trends`), capability в расширении | личный тариф **или** seat от org владельца (`grant_scope=user_or_org_seat`) | `require_search_tags_feature` |
| `browser_extension` (`BROWSER_EXTENSION`) | Браузерное расширение (`/extension/*`) | личный тариф **или** seat от org владельца (`grant_scope=user_or_org_seat`) | `require_browser_extension` |

Seat-наследование: активный участник организации получает `user_or_org_seat` фичи
с эффективного плана владельца этой org. При удалении / выходе участника
(`DELETE .../members/{id}` / `DELETE .../members/me`) доступ пересчитывается на
следующем запросе — отдельной лицензии расширения нет.

```python
async def require_manager_portal(org_id: uuid.UUID, session: AsyncSession) -> None:
    if not await BillingService(session).org_has_feature(org_id, MANAGER_PORTAL):
        raise PermissionDeniedError(...)

async def require_search_tags_feature(session: AsyncSession, user_id: str) -> None:
    if not await BillingService(session).user_has_feature(uuid.UUID(user_id), SEARCH_TAGS):
        raise PermissionDeniedError(...)
```

Лимиты плана (`check_organizations_limit`, `check_members_limit`) устроены
аналогично — это проверки квоты по тарифу, а не проверки прав. Отдельного
лимита на количество кабинетов маркетплейсов нет: в одной org — не более
одного кабинета на маркетплейс (бизнес-правило `MarketplaceAccountService`,
409 при повторном подключении), поэтому реальный рычаг масштабирования —
`max_organizations`, а не число кабинетов.

> **Не путать:** `search_tags` — это фича тарифа для доступа к API
> MarketHacker. Раздел `analytics` в `section_permissions` — это группа меню
> кабинета WB (`seller.wildberries.ru`), совершенно другой уровень доступа
> (см. [Модель доступа к кабинетам MP](./marketplace-access-model.md)).

---

## JWT — только личность пользователя

Токен не хранит «текущую организацию» или «текущий кабинет» — у пользователя
может быть несколько организаций одновременно, и переключаться между ними
на бэкенде нечему: доступ к каждому конкретному ресурсу проверяется из БД по
`org_id`/`account_id` из URL при каждом запросе.

```json
{
  "sub": "user_uuid",
  "jti": "unique_token_id",
  "iat": 1780000000,
  "exp": 1780000900,
  "type": "access",
  "is_superadmin": false
}
```

`is_superadmin` есть в JWT только у платформенного суперадмина; нужен для
`require_superuser` в admin-panel, к организациям пользователя не относится.

Права сотрудников поддержки (чаты, сброс пароля пользователя и т.п.) лежат в
`support_staff_grants` и проверяются на сервере. Среди них:

| Право | Зачем |
|-------|-------|
| `users:read` | Список и карточка пользователей |
| `users:password:reset` | Отправить ссылку сброса пароля |
| `users:mfa:reset` | Сбросить MFA |
| `clients:work` | Раздел «Работа с клиентами»: очередь, карточки, контакты, встречи |
| `clients:manage` | Всё из `clients:work`, назначение ответственных и настройки раздела |

Выдача — в admin-panel: Клиенты → Сотрудники (`/staff`). Подробнее:
[password-recovery.md](../integrations/password-recovery.md),
[client-work.md](./client-work.md).

Про токены — в [Аутентификации](./authentication.md).

---

## Алгоритм проверки для эндпоинтов организации

Большинство эндпоинтов `/organizations/{org_id}/...` защищены зависимостью
`require_org_path_context`, которая проверяет членство и включает RLS-контекст
БД для этого запроса:

```python
async def require_org_path_context(
    org_id: Annotated[uuid.UUID, Path()],
    user_id: Annotated[str, Depends(get_current_user_id)],
    session: Annotated[AsyncSession, Depends(get_db)],
) -> uuid.UUID:
    authz = OrganizationAccess(OrganizationRepository(session), MembershipRepository(session))
    await authz.assert_member(uuid.UUID(user_id), org_id)
    _org_id_ctx.set(str(org_id))
    return org_id
```

Действия, требующие владения (создание/изменение/удаление org, приглашения,
управление грантами на кабинеты), дополнительно вызывают
`OrganizationAccess.assert_owner` внутри соответствующего сервиса — это не
дублирование, а разные уровни: «состоит в команде» vs «управляет».

---

## API управления доступом

| Метод | Путь | Кто может |
|---|---|---|
| `GET` | `/organizations` | Любой пользователь — свои org (владелец + член) |
| `POST` | `/organizations` | Любой пользователь (лимит по тарифу) |
| `PATCH` | `/organizations/{org_id}` | Только владелец |
| `DELETE` | `/organizations/{org_id}` | Только владелец |
| `GET` | `/organizations/{org_id}/members` | Член org (требует фичу `team_management`) |
| `DELETE` | `/organizations/{org_id}/members/me` | Участник (не владелец) — покинуть org; отзыв MP-грантов |
| `DELETE` | `/organizations/{org_id}/members/{user_id}` | Только владелец |
| `GET`/`POST`/`DELETE` | `/organizations/{org_id}/invitations` | Только владелец |
| `GET` | `/invitations/preview/{token}` | Публично (по токену приглашения) |
| `POST` | `/invitations/accept/{token}` | Auth: принять (email аккаунта = email приглашения) |
| `POST` | `/invitations/accept-register/{token}` | Регистрация + accept; email берётся из invitation |
| `POST`/`DELETE` | `/organizations/{org_id}/marketplace-accounts/{id}/access/{user_id}` | Только владелец |
| `PUT` | `/organizations/{org_id}/marketplace-accounts/{id}/access/{user_id}/role` | Только владелец — назначить роль доступа MP |
| `GET` | `/organizations/{org_id}/marketplace-accounts/{id}/access/{user_id}/effective` | Владелец / сам участник — effective ACL |
| `GET`/`CRUD` | `/organizations/{org_id}/wb-access/roles` | Владелец — именованные роли (per marketplace) |
| `GET`/`PUT` | `/organizations/{org_id}/marketplace-accounts/{id}/access/{user_id}/sections/{key}` | Legacy write-through (deprecated как источник истины) |

---

## Приглашения

Приглашение (`OrganizationInvitation`) не несёт роли Manager Portal. Владелец
при создании сразу указывает `account_grants` — список кабинетов и опционально
`roleId` роли доступа MP. Гранты применяются атомарно в момент
`accept_invitation`/`accept_with_register`. Роль в grant должна совпадать с
маркетплейсом кабинета; иначе при accept — ошибка валидации.

Регистрация по приглашению (`accept-register`): email **всегда** из записи
приглашения; клиентский email игнорируется (при несовпадении — 403). Это
защита от подмены адреса при регистрации в org.

---

## Суперадмины платформы

`is_superadmin` — атрибут пользователя на уровне платформы (не организации),
используется только в admin-panel для доступа к межорганизационным
инструментам поддержки. Проверяется зависимостью `require_superuser` и
полностью независим от `OrganizationAccess` — суперадмин не становится
автоматически владельцем чужих организаций, у него отдельный набор
административных эндпоинтов.

---

## Связанные документы

| Документ | Содержание |
|---|---|
| [Модель доступа к кабинетам MP](./marketplace-access-model.md) | Привязка к кабинету, gateway, приглашения |
| [Роли доступа к кабинетам MP](./wb-access-roles.md) | Именованные роли, grants, per-marketplace каталог |
| [Аутентификация](./authentication.md) | JWT, refresh tokens, MFA |
| [Модель данных](./data-model.md) | ER-диаграмма, таблицы |
| [Биллинг и оплата](./billing.md) | Тарифы, фичи, лимиты |
