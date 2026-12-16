# Работа с клиентами — план реализации

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Очередь, карточка, история контактов, встречи и уведомления для работы сотрудников с новыми клиентами в admin-panel.

**Architecture:** Новый модуль бэкенда `modules/client_work` (api / application / domain / infrastructure, как `measurement_dispute`). Карточка создаётся в транзакции самостоятельной регистрации; уведомления шлёт ARQ cron раз в минуту через служебного бота с атомарными отметками в БД. admin-panel получает раздел `/clients`, индикаторы в `/users` и ссылку из карточки пользователя.

**Tech Stack:** FastAPI, SQLAlchemy 2 async, Alembic, ARQ, pytest (+testcontainers); Next.js 16, React 19, TypeScript, Tailwind 4, собственные `ui.tsx`/`useApi`/`useMutation`.

**Spec:** `docs/superpowers/specs/2026-12-16-client-work-design.md`

## Global Constraints

- Репозитории раздельные: `backend/`, `admin-panel/`, `docs/` — коммиты в каждом своём репозитории.
- Без новых зависимостей (часовой пояс — `zoneinfo.ZoneInfo("Europe/Moscow")` из stdlib).
- Типизация: без `Any` в новом коде, кроме мест, где этого требует существующий интерфейс (`ctx: dict[str, Any]` ARQ, `dict[str, Any]` payload аудита). TS: без `any`, все структуры — `interface`/`type`.
- Тексты UI и ошибок — на русском, из спеки дословно; без внутренних кодов, имён таблиц, классов.
- Время в БД — `timestamptz` UTC; «сегодня» и вывод — `Europe/Moscow`.
- Ответственный = активный суперадмин или активный сотрудник с `clients:work`/`clients:manage`.
- Права: `clients:work`, `clients:manage`; `clients:manage` включает всё из `clients:work`.
- Миграция: `backend/alembic/versions/20261216_0068_client_work.py`, `revision = "20261216_0068"`, `down_revision = "20261127_0067"`.
- Проверки перед коммитом бэкенда: `make lint`, `make typecheck`, соответствующие тесты. admin-panel: `npm run lint`, `npm run build`.
- Не менять существующее поведение `GET /admin/users` (только добавить поля), регистрации и служебного бота.

## Review Focus

1. Запись результата в просроченной карточке без нового срока оставила бы её просроченной. Правило: при записи результата с итоговым открытым этапом `next_action` и `next_action_due_at` обязательны в запросе, срок — в будущем. А `PATCH` карточки только телефона срок не проверяет. Тесты — Task 4.
2. Ответственный потерял право или деактивирован — карточка остаётся с ним, в списке ответственных для назначения его нет, назначить его заново нельзя (422). Тест — Task 4.
3. Пользователь удалён — карточка, контакты, встречи удаляются каскадом; автор контакта, удалённый как пользователь, отображается как «—». Тест — Task 2 (FK в миграции).
4. Поиск с символами `%`/`_` — экранирование в `ILIKE`, не «найти всё». Тест — Task 3.
5. Telegram выключен (`NOTIFY_TELEGRAM_ENABLED=false`) — cron не ставит отметок, после включения уведомления уходят один раз. Тест — Task 5.

---

### Task 1: Домен — коды, правила, границы дня

**Files:**
- Create: `backend/src/markethacker/modules/client_work/__init__.py` (+ `domain/__init__.py`, `application/__init__.py`, `infrastructure/__init__.py`, `api/__init__.py` — пустые)
- Create: `backend/src/markethacker/modules/client_work/domain/codes.py`
- Create: `backend/src/markethacker/modules/client_work/domain/rules.py`
- Create: `backend/src/markethacker/modules/client_work/domain/queues.py`
- Test: `backend/tests/unit/client_work/test_rules.py`, `backend/tests/unit/client_work/test_queues.py`

**Interfaces:**
- Produces (`codes.py`): `StrEnum`-классы
  - `ClientStage`: `NEW="new"`, `CONTACTED="contacted"`, `WAITING_REPLY="waiting_reply"`, `MEETING_SCHEDULED="meeting_scheduled"`, `ACTIVATED="activated"`, `CLOSED="closed"`; `OPEN_STAGES: frozenset[ClientStage]` = первые четыре.
  - `CloseReason`: `no_response`, `declined`, `not_target`, `other`.
  - `ContactChannel`: `email`, `telegram`, `meeting`, `phone`.
  - `ContactOutcome`: `message_sent`, `client_replied`, `talked`, `no_answer`.
  - `MeetingStatus`: `planned`, `held`, `no_show`, `cancelled`.
  - `CardSource`: `registration`, `manual`.
  - `ClientQueue`: `new`, `today`, `overdue`, `all`.
  - Константы: `FIRST_CONTACT_ACTION = "Первый контакт"`, `MAX_NEXT_ACTION_LENGTH = 500`, `MAX_CLOSE_COMMENT_LENGTH = 1000`, `MAX_CONTACT_COMMENT_LENGTH = 2000`, `MAX_MEETING_LINK_LENGTH = 500`, `MAX_PHONE_LENGTH = 32`, `MOSCOW_TZ = ZoneInfo("Europe/Moscow")`.
- Produces (`rules.py`):
  - `@dataclass(frozen=True, slots=True) class CardState: stage: ClientStage; next_action: str | None; next_action_due_at: datetime | None; close_reason: CloseReason | None; close_comment: str | None`
  - `def normalize_card_state(state: CardState) -> CardState` — для открытого этапа требует непустой `next_action` (strip, ≤500) и `next_action_due_at`, обнуляет причину; для `activated` обнуляет шаг и причину; для `closed` обнуляет шаг, требует причину, для `other` — непустой комментарий (≤1000). Ошибки — `markethacker.shared.exceptions.ValidationError` с текстами спеки: «Укажите следующий шаг и срок», «Укажите причину закрытия», «Опишите причину».
  - `def ensure_due_in_future(due_at: datetime, now: datetime) -> None` — «Срок следующего шага должен быть в будущем».
  - `def normalize_phone(raw: str | None) -> str | None` — strip; пусто → `None`; допустимы цифры, пробел, `+`, `-`, `(`, `)`; от 5 до 32 символов, иначе «Проверьте номер телефона».
  - `def normalize_meeting_link(raw: str) -> str` — strip; `https://`, ≤500, иначе «Ссылка на встречу должна начинаться с https://» / «Слишком длинная ссылка на встречу».
  - `def ensure_contacted_at_not_future(contacted_at: datetime, now: datetime) -> None` — допуск 1 минута; «Время контакта не может быть в будущем».
- Produces (`queues.py`): `def moscow_day_bounds(now: datetime) -> tuple[datetime, datetime]` — начало текущих суток и начало завтрашних по Москве, оба в UTC.

- [ ] **Step 1: Write failing tests**

```python
# test_rules.py
def test_open_stage_requires_next_action_and_due(): ...  # NEW без due → ValidationError("Укажите следующий шаг и срок")
def test_open_stage_strips_action_and_clears_close_reason(): ...
def test_activated_clears_next_action(): ...  # ACTIVATED → next_action is None and due is None
def test_closed_requires_reason(): ...        # "Укажите причину закрытия"
def test_closed_other_requires_comment(): ... # "Опишите причину"
def test_due_in_past_rejected(): ...
def test_phone_normalization():               # "+7 (999) 123-45-67" ok; "" → None; "abc" → error
def test_meeting_link_requires_https():       # "http://telemost.yandex.ru/j/1" → error
def test_contacted_at_future_rejected(): ...  # now + 2 min → error; now + 30 s → ok

# test_queues.py
def test_moscow_day_bounds_late_evening_utc():
    now = datetime(2026, 12, 16, 22, 30, tzinfo=UTC)  # 01:30 MSK 17 дек
    assert moscow_day_bounds(now) == (datetime(2026, 12, 16, 21, 0, tzinfo=UTC), datetime(2026, 12, 17, 21, 0, tzinfo=UTC))
def test_moscow_day_bounds_morning_utc():
    now = datetime(2026, 12, 16, 6, 0, tzinfo=UTC)
    assert moscow_day_bounds(now) == (datetime(2026, 12, 15, 21, 0, tzinfo=UTC), datetime(2026, 12, 16, 21, 0, tzinfo=UTC))
```

- [ ] **Step 2: Run, expect FAIL (ImportError)** — `cd backend && make test-unit` (или `uv run pytest tests/unit/client_work -v` с переменными из Makefile)
- [ ] **Step 3: Implement `codes.py`, `rules.py`, `queues.py`**
- [ ] **Step 4: Run, expect PASS**; `make lint typecheck`
- [ ] **Step 5: Commit** — `git commit -m "feat(client_work): add domain codes and card rules"`

---

### Task 2: Модели, миграция, права

**Files:**
- Create: `backend/src/markethacker/modules/client_work/domain/models.py`
- Create: `backend/alembic/versions/20261216_0068_client_work.py`
- Modify: `backend/src/markethacker/infrastructure/database/all_models.py` (импорт моделей)
- Modify: `backend/src/markethacker/modules/support/domain/permissions.py` (`clients:work`, `clients:manage` в `SUPPORT_PERMISSIONS`, константы `PERM_CLIENTS_WORK`, `PERM_CLIENTS_MANAGE`)
- Test: `backend/tests/integration/test_client_work_migration.py`

**Interfaces:**
- Produces ORM (`Base`, `TimestampMixin` где в спеке есть `created_at`/`updated_at`):
  - `ClientWorkCard` (`client_work_cards`), `ClientWorkContact` (`client_work_contacts`), `ClientWorkMeeting` (`client_work_meetings`), `ClientWorkSettings` (`client_work_settings`, `id: int` PK default 1, `first_contact_hours: int` default `DEFAULT_FIRST_CONTACT_HOURS = 24`, `updated_by`).
  - Поля, типы, FK (`ON DELETE CASCADE` для `user_id`, `SET NULL` для `assignee_id`/`author_id`/`created_by_id`/`updated_by`), check-ограничения и индексы — ровно по разделу «Данные» спеки. Check-значения строятся из enum'ов Task 1.
  - Имена check-ограничений: `ck_client_work_cards_open_has_next_action`, `ck_client_work_cards_closed_has_reason`, `ck_client_work_cards_stage`, `ck_client_work_cards_close_reason`, `ck_client_work_cards_source`, `ck_client_work_contacts_channel`, `ck_client_work_contacts_outcome`, `ck_client_work_meetings_status`.
- Produces: `PERM_CLIENTS_WORK = "clients:work"`, `PERM_CLIENTS_MANAGE = "clients:manage"`.

- [ ] **Step 1: Write failing test**

```python
async def test_open_card_without_next_action_rejected_by_db(session_factory): ...
    # INSERT stage='new', next_action NULL → IntegrityError (ck_client_work_cards_open_has_next_action)
async def test_closed_card_without_reason_rejected_by_db(session_factory): ...
async def test_deleting_user_cascades_card_contacts_meetings(session_factory): ...
async def test_deleting_author_keeps_contact_with_null_author(session_factory): ...
```

- [ ] **Step 2: Run, expect FAIL** — `make test-integration` (фильтр `-k client_work_migration`)
- [ ] **Step 3: Implement models, migration (upgrade/downgrade), all_models import, permissions**
- [ ] **Step 4: Run, expect PASS**; `make lint typecheck`
- [ ] **Step 5: Commit** — `feat(client_work): add tables and staff permissions`

---

### Task 3: Репозиторий, сведения из источников, настройки, хук регистрации

**Files:**
- Create: `backend/src/markethacker/modules/client_work/infrastructure/repository.py`
- Create: `backend/src/markethacker/modules/client_work/infrastructure/source_reader.py`
- Create: `backend/src/markethacker/modules/client_work/application/settings_service.py`
- Create: `backend/src/markethacker/modules/client_work/application/registration_hook.py`
- Modify: `backend/src/markethacker/modules/auth/application/service.py` (`register`, после `_maybe_grant_welcome_subscription`)
- Modify: `backend/src/markethacker/modules/telegram/application/service.py` (`_register_telegram_user`, после `_maybe_grant_welcome_subscription`)
- Test: `backend/tests/integration/test_client_work_registration.py`

**Interfaces:**
- Produces (`repository.py`) `class ClientWorkRepository(session: AsyncSession)`:
  - `async def insert_card_if_absent(*, user_id: UUID, stage: ClientStage, next_action: str, next_action_due_at: datetime, source: CardSource, assignee_id: UUID | None) -> bool` — `INSERT … ON CONFLICT (user_id) DO NOTHING`, `True` если вставлено.
  - `async def get_card(user_id: UUID) -> ClientWorkCard | None`, `get_card_for_update(user_id) -> ClientWorkCard | None` (`SELECT … FOR UPDATE`).
  - `async def list_cards(*, queue: ClientQueue, stage: ClientStage | None, assignee: AssigneeFilter, search: str | None, sort: ClientSort, page: int, page_size: int, now: datetime) -> tuple[list[ClientQueueRow], int]`; `AssigneeFilter = Literal["me", "none"] | UUID` с отдельным `actor_id` для `me`; `ClientSort = Literal["due", "created"]`. Поиск: `ILIKE` по `users.email`/`users.full_name` с экранированием `\`, `%`, `_` (`escape="\\"`). Условия очередей — по таблице «Очереди» спеки через `moscow_day_bounds(now)`.
  - `@dataclass(frozen=True, slots=True) class ClientQueueRow: user_id, email, full_name, registered_at, stage, assignee_id, assignee_name, next_action, next_action_due_at, last_contact_at, last_contact_channel, plan_display_name: str`.
  - `async def count_queues(now: datetime) -> QueueCounters` (`new`, `today`, `overdue`: int).
  - `async def add_contact(...) -> ClientWorkContact`, `list_contacts(user_id) -> list[ContactRow]` (с именем автора), `add_meeting(...)`, `get_meeting(user_id, meeting_id)`, `list_meetings(user_id)`.
  - `async def get_card_summaries(user_ids: list[UUID]) -> dict[UUID, CardSummary]` — `stage`, `last_contact_at`, `last_contact_channel` (для `/admin/users`).
  - Захваты для cron (по спеке, `UPDATE … RETURNING`): `claim_registration_notifications(limit: int) -> list[UUID]`, `release_registration_notification(user_id)`, `claim_overdue(now, limit) -> list[OverdueClaim]` (`user_id`, `next_action`, `due_at`, `assignee_label`), `release_overdue(user_id, previous: datetime | None)`, `claim_meetings_before(now, limit) -> list[MeetingClaim]`, `release_meeting_before(meeting_id)`, `claim_meetings_after(now, limit) -> list[MeetingClaim]`, `release_meeting_after(meeting_id)`. `limit = 50` на тип за проход.
- Produces (`source_reader.py`) `class ClientSourceReader(session)`: `async def read(user_id: UUID) -> ClientSourceFacts`; `ClientSourceFacts` — dataclass: `email`, `full_name`, `registered_at`, `registration_method: Literal["email", "telegram"] | None`, `telegram_username: str | None`, `telegram_linked: bool`, `plan_display_name: str`, `subscription_status: str | None`, `last_login_at`, `last_active_at`, `last_paid_at: datetime | None`, `first_ai_run: FirstAiRun | None` (`kind: Literal["card_audit", "reviews_analysis", "card_generate"]`, `completed_at`). Источники — таблица «Сведения из источников» спеки; подписка через `AdminRepository.get_subscription_summaries_for_users` (тот же текст «Бесплатный»).
- Produces (`settings_service.py`) `class ClientWorkSettingsService(session)`: `get_or_create() -> ClientWorkSettings`, `get_first_contact_hours() -> int`, `update(*, updated_by: UUID, first_contact_hours: int) -> int` (1–168, иначе «Срок первого контакта — от 1 до 168 часов»; пишет аудит `client_work.settings_updated`).
- Produces (`registration_hook.py`): `async def create_card_for_self_registration(session: AsyncSession, user_id: UUID, *, now: datetime | None = None) -> bool` — `insert_card_if_absent(stage=NEW, next_action=FIRST_CONTACT_ACTION, due=now + hours, source=REGISTRATION, assignee_id=None)`.
- В `AuthService.register` и `TelegramService._register_telegram_user` — ленивый импорт и вызов хука (по образцу `_maybe_grant_welcome_subscription`; в `AuthService` только при `self._session is not None`).

- [ ] **Step 1: Write failing tests**

```python
async def test_email_registration_creates_single_card(client, session_factory):
    # POST /auth/register → card: stage "new", next_action "Первый контакт", source "registration",
    # assignee NULL, due ≈ created_at + 24h (±1 min)
async def test_hook_is_idempotent(session_factory):
    # второй вызов create_card_for_self_registration → False, карточек 1
async def test_telegram_registration_creates_card(session_factory): ...
    # TelegramService._register_telegram_user(first_name="Ivan") → карточка есть
async def test_invited_member_registration_creates_no_card(client, session_factory): ...
    # owner приглашает email → POST accept-register → карточки нет
async def test_first_contact_hours_setting_applies(session_factory): ...  # update(…, 2) → due ≈ +2h
async def test_queue_search_escapes_wildcards(session_factory): ...
    # пользователи "a%b@x.ru" и "ab@x.ru"; search="a%b" → только первый
async def test_source_reader_first_ai_run_and_last_payment(session_factory): ...
    # completed card_audit и более ранний completed reviews_analysis → kind "reviews_analysis";
    # is_paid платёж → last_paid_at
```

- [ ] **Step 2: Run, expect FAIL**
- [ ] **Step 3: Implement repository, source reader, settings service, hook, вызовы хука**
- [ ] **Step 4: Run, expect PASS**; существующие `tests/integration/test_auth.py` тоже зелёные; `make lint typecheck`
- [ ] **Step 5: Commit** — `feat(client_work): create card on self registration`

---

### Task 4: Сервис и Admin API

**Files:**
- Create: `backend/src/markethacker/modules/client_work/application/access.py`
- Create: `backend/src/markethacker/modules/client_work/application/service.py`
- Create: `backend/src/markethacker/modules/client_work/api/schemas.py`
- Create: `backend/src/markethacker/modules/client_work/api/admin_router.py`
- Modify: `backend/src/markethacker/main.py` (импорт и `app.include_router(client_work_admin_router, prefix=API_PREFIX)` рядом с другими admin-роутерами)
- Modify: `backend/src/markethacker/modules/admin/api/schemas.py` (`AdminUserResponse`: `client_work_stage: str | None = None`, `client_work_last_contact_at: datetime | None = None`, `client_work_last_contact_channel: str | None = None`)
- Modify: `backend/src/markethacker/modules/admin/api/router.py` (`list_users` и `GET /admin/users/{user_id}`: `ClientWorkRepository.get_card_summaries` и заполнение полей; `_admin_user_response` получает необязательную сводку)
- Test: `backend/tests/integration/test_client_work_api.py`

**Interfaces:**
- Consumes: Task 1–3.
- Produces (`access.py`):
  - `def require_client_work() -> Callable[..., Awaitable[str]]` — FastAPI-зависимость: активный пользователь и (`clients:work` ∈ perms или `clients:manage` ∈ perms) через `SupportAccess.permissions_for`; иначе `PermissionDeniedError("Нет доступа к разделу")`. Возвращает `str(user_id)`.
  - `require_client_manage = require_staff_permission(PERM_CLIENTS_MANAGE)` (из `admin/application/access.py`).
  - `async def can_be_assignee(session, user_id: UUID) -> bool`; `async def list_assignees(session) -> list[AssigneeOption]` (`id`, `label` = `full_name or email`) — активные суперадмины + активные гранты с одним из двух прав.
- Produces (`service.py`) `class ClientWorkService(session, *, now: Callable[[], datetime] = lambda: datetime.now(UTC))`, методы (все пишут аудит по таблице спеки через `AuditLogRepository.log`, `user_id` = сотрудник, payload с `client_user_id`):
  - `take_into_work(*, actor_id, user_id, next_action, next_action_due_at) -> None` — 404 «Клиент не найден», 409 «Клиент уже в работе»; source `manual`, assignee = actor; `client_work.card_created`.
  - `update_card(*, actor_id, user_id, patch: CardPatch) -> None` — `CardPatch`: `stage`, `next_action`, `next_action_due_at`, `close_reason`, `close_comment`, `contact_phone` (все необязательные; поле «не передано» ≠ `None` через `model_fields_set` в роутере). `ensure_due_in_future` — только если срок передан. Итог проходит `normalize_card_state`.
  - `claim(*, actor_id, user_id)` — 409 «У клиента уже есть ответственный».
  - `set_assignee(*, actor_id, user_id, assignee_id: UUID | None)` — `can_be_assignee`, иначе 422 «Этого сотрудника нельзя назначить ответственным».
  - `record_contact(*, actor_id, user_id, channel, outcome, comment, contacted_at, stage, next_action, next_action_due_at, close_reason, close_comment)` — одна транзакция: контакт + обновление `last_contact_*` (если `contacted_at` новее текущего) + смена этапа/шага. Если итоговый этап открытый — `next_action` и `next_action_due_at` обязательны в запросе (Review Focus 1) и срок в будущем.
  - `schedule_meeting(*, actor_id, user_id, starts_at, link, set_stage: bool, next_action, next_action_due_at) -> UUID` — `starts_at` в будущем («Время встречи должно быть в будущем»); при `set_stage` — этап `meeting_scheduled`.
  - `update_meeting(*, actor_id, user_id, meeting_id, starts_at, link, status, outcome_comment)` — перенос/ссылка только для `planned` (иначе 422 «Встреча уже завершена»); перенос сбрасывает обе отметки напоминаний; `held`/`no_show` создают контакт `meeting`/`talked`|`no_answer`.
  - `get_card_view(user_id) -> ClientCardView` (карточка + `ClientSourceFacts` + контакты + встречи), `list_queue(...)`, `counters()`.
- Produces API (`/admin/clients`, ответы `APIResponse[...]`/`PaginatedResponse[...]` как в `admin/api/router.py`, схемы — `CamelModel`): все эндпоинты таблицы «API» спеки; `GET /settings`, `PATCH /settings` объявить до `/{user_id}`. Каждый мутационный эндпоинт делает `await session.commit()`.
- JSON-поля для фронта (camelCase): queue item — `userId, email, fullName, registeredAt, planDisplayName, stage, assigneeId, assigneeName, nextAction, nextActionDueAt, isOverdue, lastContactAt, lastContactChannel`; card — `work {stage, assigneeId, assigneeName, nextAction, nextActionDueAt, closeReason, closeComment, contactPhone, source, createdAt}`, `client {…ClientSourceFacts}`, `contacts[] {id, channel, outcome, comment, contactedAt, authorName}`, `meetings[] {id, startsAt, link, status, outcomeComment}`, `canManage: boolean`.

- [ ] **Step 1: Write failing tests** (хелперы `_admin_headers`/`_register_user` — по образцу `test_admin_mh_credits_grants.py`; сотрудник с грантом — вставка в `support_staff_grants` + вход через `/admin/auth/login`)

```python
async def test_staff_without_permission_gets_403(...): ...           # grant ["users:read"] → GET /admin/clients 403
async def test_queue_new_today_overdue(...): ...                    # три карточки, сдвиг due в БД; counters == {new, today, overdue}
async def test_record_contact_sets_indicator_and_next_step(...):    # POST contacts → GET /admin/users item.clientWorkLastContactChannel == "email"
async def test_record_contact_open_stage_requires_next_step(...):   # без nextAction → 422 "Укажите следующий шаг и срок"
async def test_patch_phone_on_overdue_card_without_due_ok(...): ... # только contactPhone → 200
async def test_close_requires_reason(...): ...                       # stage closed без closeReason → 422
async def test_worker_cannot_assign_other(...): ...                  # clients:work → PUT assignee 403
async def test_manager_cannot_assign_user_without_permission(...):   # 422 "Этого сотрудника нельзя назначить ответственным"
async def test_inactive_staff_not_in_assignees(...): ...             # grant is_active=false → нет в /assignees
async def test_claim_twice_conflict(...): ...                        # 409
async def test_take_into_work_existing_user(...): ...                # POST /admin/clients/{id} → source "manual", assignee = actor; повтор → 409
async def test_meeting_https_and_outcome_creates_contact(...): ...   # http → 422; held → contact channel "meeting"
async def test_reschedule_resets_reminder_marks(...): ...
async def test_client_work_endpoints_do_not_touch_billing_or_roles(...):
    # PATCH /admin/clients/{id} с полями isSuperuser/isActive/planId → 422 (схемы запросов client_work: extra="forbid"); users.is_superuser и подписка не изменились
async def test_settings_require_manage(...): ...                     # clients:work → 403; manage → PATCH 48 ok; 0 → 422
```

- [ ] **Step 2: Run, expect FAIL**
- [ ] **Step 3: Implement access, service, schemas, router, main.py, admin users list fields**
- [ ] **Step 4: Run, expect PASS**; существующие admin-тесты зелёные; `make lint typecheck`
- [ ] **Step 5: Commit** — `feat(client_work): add admin API and user list indicators`

---

### Task 5: Уведомления (служебный бот, cron)

**Files:**
- Modify: `backend/src/markethacker/config/settings.py` (`notify_telegram_clients_topic_id: int | None = None` рядом с `notify_telegram_support_topic_id`)
- Modify: `backend/src/markethacker/infrastructure/telegram/notify.py` (`self._clients_topic_id`; методы ниже)
- Create: `backend/src/markethacker/modules/client_work/application/notifications.py`
- Create: `backend/src/markethacker/modules/client_work/infrastructure/jobs.py`
- Modify: `backend/src/markethacker/infrastructure/jobs/worker.py` (`_process_client_work_notifications = _instrument(process_client_work_notifications)` в `functions` и `cron(..., minute=set(range(60)), run_at_startup=False, unique=True, timeout=120)`)
- Modify: `backend/.env.example` (`NOTIFY_TELEGRAM_CLIENTS_TOPIC_ID=` рядом с прочими `NOTIFY_TELEGRAM_*`, либо добавить блок, если их там нет)
- Test: `backend/tests/integration/test_client_work_notifications.py`

**Interfaces:**
- Produces (`NotifyTelegramService`):
  - `@property clients_configured -> bool` — `configured and self._clients_topic_id is not None`.
  - `async def notify_client_registration(*, user_id: UUID) -> bool` — «<b>Новая регистрация</b>», кнопка «Открыть карточку» → `{admin_panel_url}/clients/{user_id}`. Без email/имени.
  - `async def notify_client_overdue(*, user_id: UUID, next_action: str, assignee_label: str | None) -> bool` — «<b>Просрочен следующий шаг</b>», шаг, «Ответственный: …»/«не назначен».
  - `async def notify_client_meeting_soon(*, user_id: UUID, starts_at: datetime, assignee_label: str | None) -> bool` — «<b>Встреча через час</b>», время по Москве `dd.mm HH:MM`.
  - `async def notify_client_meeting_outcome_missing(*, user_id: UUID, assignee_label: str | None) -> bool` — «<b>Не отмечен итог встречи</b>».
  - Все тексты через `html.escape`.
- Produces (`notifications.py`): `class ClientWorkNotifier(session, notify: NotifyTelegramService, *, now: Callable[[], datetime])`, `async def run_once() -> NotificationRunStats` (`sent: int`, `released: int`). Если `not notify.clients_configured` — возврат без захватов. Для каждого типа: захват → `session.commit()` → отправка → при `False` освобождение и `commit()`.
- Produces (`jobs.py`): `async def process_client_work_notifications(ctx: dict[str, Any]) -> None` — сессия из `async_session_factory`, `ClientWorkNotifier(session, get_notify_telegram_service()).run_once()`, лог статистики.

- [ ] **Step 1: Write failing tests** (подменный `NotifyTelegramService`: записывает вызовы, `clients_configured` и результат отправки настраиваются)

```python
async def test_registration_notified_once(...):        # регистрация; run_once ×2 → 1 вызов notify_client_registration
async def test_manual_card_not_notified(...): ...       # source manual → 0 вызовов
async def test_failed_send_released_and_retried(...):   # 1-й run → False → marker NULL; 2-й run → True → итого 2 попытки, 1 успех
async def test_disabled_bot_sets_no_marks(...):         # clients_configured=False → run; затем True → run → 1 отправка
async def test_overdue_once_per_due_and_again_after_reschedule(...): ...
async def test_meeting_reminders_once_each(...): ...    # starts_at = now+30m → soon ×1; now сдвинут на +2h → outcome_missing ×1; held → больше нет
```

- [ ] **Step 2: Run, expect FAIL**
- [ ] **Step 3: Implement settings, notify methods, notifier, job, worker registration, .env.example**
- [ ] **Step 4: Run, expect PASS**; `make lint typecheck`
- [ ] **Step 5: Commit** — `feat(client_work): notify registrations, overdue steps and meetings`

---

### Task 6: Документация бэкенда

**Files:**
- Create: `docs/architecture/client-work.md` — назначение, этапы, права, очереди, API (по правилу документации: параметры с типом, обязательностью, допустимыми значениями, умолчанием; пример запроса/ответа для `GET /admin/clients`, `POST /admin/clients/{user_id}/contacts`; ошибки — таблица из спеки), уведомления и переменная `NOTIFY_TELEGRAM_CLIENTS_TOPIC_ID`.
- Modify: `docs/architecture/access-control.md` (раздел о правах сотрудников: `clients:work`, `clients:manage`)
- Modify: `docs/README.md` (ссылка на новый документ, если там есть оглавление архитектуры)
- Modify: `docs/superpowers/specs/2026-12-16-client-work-design.md` (статус `approved`)

- [ ] **Step 1: Write docs** (сверить имена полей с `api/schemas.py` из Task 4)
- [ ] **Step 2: Commit in `docs/`** — `docs: document client work module`

---

### Task 7: admin-panel — API-слой, меню, права

**Files:**
- Create: `admin-panel/src/lib/client-work-api.ts` — типы и функции запросов (по образцу `support-api.ts`).
- Create: `admin-panel/src/lib/client-work-labels.ts` — подписи и форматирование.
- Modify: `admin-panel/src/lib/api.ts` (`AdminUser`: `clientWorkStage?: ClientStage | null; clientWorkLastContactAt?: string | null; clientWorkLastContactChannel?: ContactChannel | null`)
- Modify: `admin-panel/src/components/sidebar.tsx` (группа «Клиенты», после «Пользователи»: «Работа с клиентами», `staffPermission: "clients:work"`, children `{ href: "/clients", label: "Очередь", exact: true }`, `{ href: "/clients/settings", label: "Настройки", permission: "clients:manage" }`; иконка из `lucide-react`, по стилю соседних)
- Modify: `admin-panel/src/app/(admin)/support/support-utils.ts` (`PERMISSION_LABELS` и описания: `clients:work` → «Работа с клиентами» / «Очередь, карточки клиентов, контакты и встречи.»; `clients:manage` → «Назначение ответственных» / «Назначение ответственных и настройки раздела «Работа с клиентами».»)

**Interfaces:**
- Produces (`client-work-api.ts`): типы `ClientStage`, `CloseReason`, `ContactChannel`, `ContactOutcome`, `MeetingStatus`, `ClientQueue` (union-строки = коды бэкенда); `ClientQueueItem`, `ClientQueueCounters`, `ClientAssignee`, `ClientCardView`, `ClientWork`, `ClientFacts`, `ClientContact`, `ClientMeeting`, `ClientWorkSettings`; запросы `RecordContactRequest`, `ScheduleMeetingRequest`, `UpdateMeetingRequest`, `UpdateCardRequest`, `TakeIntoWorkRequest` — поля = JSON из Task 4. Функции: `listClients(params)`, `getClientCounters()`, `listAssignees()`, `getClientCard(userId)`, `takeIntoWork(userId, body)`, `updateClientCard(userId, body)`, `claimClient(userId)`, `setClientAssignee(userId, assigneeId | null)`, `recordContact(userId, body)`, `scheduleMeeting(userId, body)`, `updateMeeting(userId, meetingId, body)`, `getClientWorkSettings()`, `updateClientWorkSettings(body)`.
- Produces (`client-work-labels.ts`): `STAGE_LABELS: Record<ClientStage, string>`, `OPEN_STAGES: ClientStage[]`, `CLOSE_REASON_LABELS`, `CHANNEL_LABELS` (Почта, Telegram, Встреча, Телефон), `OUTCOME_LABELS`, `MEETING_STATUS_LABELS`, `formatMoscowDateTime(iso: string | null): string` (`Intl.DateTimeFormat("ru-RU", { timeZone: "Europe/Moscow", day: "2-digit", month: "2-digit", year: "numeric", hour: "2-digit", minute: "2-digit" })`, `null` → «—»), `toMoscowInputValue(iso)` / `fromMoscowInputValue(value)` для `<input type="datetime-local">` (фиксированное смещение +03:00, Москва без перехода на летнее время).

- [ ] **Step 1: Implement files**
- [ ] **Step 2: `cd admin-panel && npm run lint && npm run build`** — без ошибок
- [ ] **Step 3: Commit** — `feat(admin): add client work API layer and navigation`

---

### Task 8: admin-panel — очередь и настройки

**Files:**
- Create: `admin-panel/src/app/(admin)/clients/page.tsx`
- Create: `admin-panel/src/app/(admin)/clients/settings/page.tsx`
- Create: `admin-panel/src/components/client-work-nav.tsx` (вкладки «Очередь»/«Настройки», по образцу `entry-points-nav.tsx`)

**Interfaces:** Consumes Task 7.

- [ ] **Step 1: Очередь** — вкладки «Новые», «На сегодня», «Просрочено» (со счётчиками из `getClientCounters`) и «Все»; queue хранится в query-параметре `?queue=`. Поиск (submit-форма, как в `users/page.tsx`), `Select` этапа (все `STAGE_LABELS`), `Select` ответственного («Все», «Мои», «Без ответственного», сотрудники из `listAssignees`), сортировка «По сроку»/«По дате регистрации». Колонки: Клиент (имя, ниже email), Регистрация, Тариф, Этап, Ответственный (или «Не назначен»), Следующий шаг (текст + срок; при `isOverdue` — значок `AlertTriangle` и подпись «Просрочено»). Строка — ссылка на `/clients/{userId}`. Пустое состояние: «Клиентов в этой очереди нет». Ошибка загрузки: «Не удалось загрузить очередь. Обновите страницу».
- [ ] **Step 2: Настройки** — поле «Срок первого контакта, часов» (1–168), кнопка «Сохранить», тост «Сохранено» / текст ошибки сервера.
- [ ] **Step 3: `npm run lint && npm run build`**
- [ ] **Step 4: Commit** — `feat(admin): add client work queue and settings pages`

---

### Task 9: admin-panel — карточка клиента

**Files:**
- Create: `admin-panel/src/app/(admin)/clients/[userId]/page.tsx`
- Create: `admin-panel/src/components/client-record-result-modal.tsx`
- Create: `admin-panel/src/components/client-meeting-modal.tsx` (создание и перенос)
- Create: `admin-panel/src/components/client-meeting-outcome-modal.tsx`

**Interfaces:** Consumes Task 7. Модалки получают `userId`, `onSaved: () => void`.

- [ ] **Step 1: Блок «О клиенте»** — поля из раздела UI спеки; «Сигнал активации»: «Аудит карточки · {дата}» / «Анализ отзывов · …» / «Генерация карточки · …» или «Пока нет»; «Открыть в Пользователях» при `users:read` (через `getSupportStaffMe`, как `users/[id]/page.tsx`).
- [ ] **Step 2: Блок «Работа»** — этап, ответственный (кнопка «Взять себе», если не назначен; `Select` назначения при `canManage`), следующий шаг и срок, телефон (редактирование inline-формой: шаг/срок/этап/причина/телефон → `updateClientCard`).
- [ ] **Step 3: Действия** — «Открыть почту» (`<a href="mailto:…">`; без email — неактивная кнопка с подсказкой «У клиента нет email»), «Открыть Telegram» (`https://t.me/{username}`, `target="_blank" rel="noopener noreferrer"`; подсказки «Telegram не привязан» / «В Telegram нет публичного имени — свяжитесь по почте»), «Записать результат», «Назначить встречу».
- [ ] **Step 4: Модалка «Записать результат»** — канал, результат, когда (по умолчанию сейчас), заметка, этап (по умолчанию текущий), следующий шаг и срок (показаны и обязательны для открытого этапа), причина + комментарий для «Закрыт». Ошибки сервера показываются в модалке.
- [ ] **Step 5: История и встречи** — таблица контактов (новые сверху; автор или «—»), список встреч со ссылкой (`target="_blank"`), статусом и действиями «Отметить итог», «Перенести», «Отменить» для `planned`.
- [ ] **Step 6: `npm run lint && npm run build`**
- [ ] **Step 7: Commit** — `feat(admin): add client work card page`

---

### Task 10: admin-panel — индикаторы в «Пользователях» и вход из карточки пользователя

**Files:**
- Modify: `admin-panel/src/app/(admin)/users/page.tsx` (колонки «Этап» и «Контакт» после «Подписка»)
- Modify: `admin-panel/src/app/(admin)/users/[id]/page.tsx` (блок «Работа с клиентом»)
- Create: `admin-panel/src/components/client-contact-indicator.tsx`
- Create: `admin-panel/src/components/take-into-work-modal.tsx`

**Interfaces:** Consumes Task 7; `ClientContactIndicator({ lastContactAt, lastContactChannel }: { lastContactAt: string | null | undefined; lastContactChannel: ContactChannel | null | undefined })`.

- [ ] **Step 1: Индикаторы** — «Этап»: `STAGE_LABELS[stage]` или «Не в работе». «Контакт»: значок `MessageCircleCheck` + «Писали» с `title`/подсказкой «{formatMoscowDateTime} · {CHANNEL_LABELS}»; значок `MessageCircleDashed` + «Не писали». Цвет — дополнительно, не единственный признак.
- [ ] **Step 2: Карточка пользователя** — при правах `clients:work`/`clients:manage` (или суперадмин): поле `clientWorkStage` в `AdminUserDetailResponse` (наследует от `AdminUserResponse`; заполнить в `GET /admin/users/{id}` в Task 4 тем же `get_card_summaries`). Есть этап → ссылка «Карточка работы с клиентом»; нет → кнопка «Взять в работу» → модалка (следующий шаг, срок) → `takeIntoWork` → переход на `/clients/{id}`.
- [ ] **Step 3: `npm run lint && npm run build`**
- [ ] **Step 4: Commit** — `feat(admin): show client work indicators in users`

---

### Task 11: Финальная проверка

- [ ] **Step 1:** `cd backend && make lint && make format-check && make typecheck && make test-unit && make test-integration` — всё зелёное.
- [ ] **Step 2:** `cd admin-panel && npm run lint && npm run build` — без ошибок.
- [ ] **Step 3:** Ручной сценарий приёмки (локально: `make dev` в backend, `npm run dev` в admin-panel, ARQ worker): регистрация → карточка в «Новые» и одно сообщение в теме (или лог, если бот выключен) → «Взять себе» → «Открыть почту» не меняет индикатор → «Записать результат» → индикатор «Писали» в «Пользователях» → сдвиг срока в прошлое → «Просрочено» → встреча со ссылкой Телемоста → итог. Сотрудник только с `clients:work` не видит кнопок биллинга/ролей в карточке клиента.
- [ ] **Step 4:** Сверить список «Приёмка» спеки построчно; результат — в итоговом сообщении.
