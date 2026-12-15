# Вход, аккаунт, сессии

Общие правила (cookie, заголовки, ошибки) — в [README.md](general.md). Ниже `{api}` = `https://144.31.192.138/api/v1`.

Кроме `GET /auth/me`, `GET /auth/account` и `GET /auth/sessions`, всё в этом файле описано **[из кода]**: эндпоинты входа, регистрации, паролей, 2FA, QR и удаления аккаунта на живом сайте не вызывались.

---

## GET /auth/me

Кто вошёл. **[живой ответ]** **[из наших программ]**

- Кто может: любой; без входа — `401 {"detail":"Sign in to continue."}`.
- Побочных эффектов нет. Сайт вызывает его при загрузке и при возврате на вкладку (не чаще раза в минуту), а также слушает `BroadcastChannel("spaceten-auth")`: вкладки шлют друг другу `"credentials-changed"` при смене аккаунта.

Ответ:

```json
{
  "id": "3f2504e0-4f89-41d3-9a0c-0305e82c3301",
  "username": "nova",
  "display_name": "nova",
  "role": "member",
  "verified": false,
  "support_badge": false,
  "session_id": "<session_id>"
}
```

| Поле | Тип | Значение |
|---|---|---|
| `id` | string (UUID) | id аккаунта |
| `username` | string | ник (часть адреса `/profile/<username>`) |
| `display_name` | string | имя |
| `role` | string | `member`, `moderator`, `admin`, `support` |
| `verified` | bool | галочка |
| `support_badge` | bool | значок поддержавшего |
| `session_id` | string (UUID) | id текущей сессии (совпадает с `current:true` в `/auth/sessions`) |

```js
const me = await fetch("/api/v1/auth/me", { credentials: "same-origin" })
  .then(r => r.ok ? r.json() : null);
```

---

## GET /auth/captcha

Картинка-капча для входа, регистрации, сброса пароля, анонимной жалобы, **создания блога, бюллетеня и темы форума**, а с 14.12 — и для каждого ответа на форуме. **[живой ответ 15.12]** Кто может: любой, вход не нужен.

Ответ: `{ "id": "<uuid>", "image": "data:image/png;base64,…" }` — `image` вставляется в `<img src>`, размер 128×37. Заголовок — `Cache-Control: no-store` (без `private`). Капчу вводит человек. В следующий запрос передаются `captcha_id` = `id` и `captcha` = введённый текст. После любой ошибки сайт запрашивает новую капчу. Капча одноразовая: и после удачной попытки нужна новая.

```js
const cap = await fetch("/api/v1/auth/captcha", { credentials: "same-origin" }).then(r => r.json());
```

---

## POST /auth/login

**[из кода]** Кто может: кто угодно.

Тело:

| Поле | Тип | |
|---|---|---|
| `email` | string | |
| `password` | string | |
| `captcha_id` | string | из `/auth/captcha` |
| `captcha` | string | текст с картинки |

Ответ — два варианта:

1. Сразу вошёл: объект как у `/auth/me`, сервер ставит cookie.
2. Нужен второй шаг (2FA или код из письма): объект с полем `ticket` (`{"ticket": "...", ...}`). Тогда — `POST /auth/login/factor`.

Сайт хранит последний e-mail в `localStorage["spaceten_email"]`, если отмечено «запомнить».

```js
await fetch("/api/v1/auth/login", {
  method: "POST", credentials: "same-origin",
  headers: { "Content-Type": "application/json", "X-SpaceTen-Request": "1" },
  body: JSON.stringify({ email, password, captcha_id: cap.id, captcha: text }),
});
```

## POST /auth/login/factor

**[из кода]** Тело: `{ "ticket": string, "code": string }`. Ответ — объект как у `/auth/me` (вход выполнен).

## POST /auth/register

**[из кода]** Тело:

| Поле | Тип | |
|---|---|---|
| `email` | string | |
| `password` | string | |
| `captcha_id`, `captcha` | string | |
| `display_name` | string | имя |
| `username` | string \| null | ник, можно не задавать |
| `agree` | bool | согласие с правилами |

Ответ: либо объект как у `/auth/me`, либо `{ticket, ...}` если включено подтверждение почты кодом (это включают на сайте). Тогда — `POST /auth/register/confirm` с `{ticket, code}`.

## POST /auth/logout

**[из кода]** **[из наших программ]** Тела нет. Сайт после этого сбрасывает весь кэш и уходит на `/`.

```js
await fetch("/api/v1/auth/logout", { method: "POST", credentials: "same-origin", headers: { "X-SpaceTen-Request": "1" } });
```

---

## Сброс пароля

### POST /auth/password/reset

**[из кода]** Тело: `{ "email": string, "captcha_id": string, "captcha": string }`. Ответ: `{ "ticket": string }` (код уходит на почту).

### POST /auth/password/reset/confirm

**[из кода]** Тело: `{ "ticket": string, "code": string, "new_password": string, "factor": string | null }` (`factor` — код 2FA, если включена). После успеха сайт ведёт на `/login`.

---

## GET /auth/account

Настройки аккаунта. **[живой ответ]** Кто может: вошедший, только про себя.

```json
{
  "email": "<email>",
  "username": "nova",
  "language": "en",
  "private": false,
  "comment_policy": "none",
  "message_policy": "none",
  "show_presence": false,
  "email_verified": true,
  "email_verified_by_policy": false,
  "two_factor_enabled": false
}
```

| Поле | Тип | |
|---|---|---|
| `email` | string | **личные данные, не логировать** |
| `language` | string | `en` |
| `private` | bool | профиль только для друзей |
| `comment_policy` | string | кто может писать в профиль: `everyone`, `friends`, `none` |
| `message_policy` | string | кто может писать в личку: `everyone`, `friends`, `none` |
| `show_presence` | bool | показывать «в сети» |
| `two_factor_enabled` | bool | |

Изменение `private`, `show_presence`, `comment_policy`, `message_policy` идёт **не сюда, а в `PATCH /me/profile`** (см. [people-profile.md](people-profile.md)).

## PATCH /auth/account

Смена e-mail, ника, имени, пароля. **[из кода]**

Тело (всё, что не меняется, сайт шлёт как `null`):

| Поле | Тип | |
|---|---|---|
| `current_password` | string | обязателен |
| `new_password` | string \| null | в форме сайта 12…128 символов **[из кода 15.12]** |
| `email` | string \| null | новый адрес |
| `username` | string \| null | новый ник |
| `display_name` | string \| null | новое имя |
| `verify_email` | bool | `true` — «пришлите код на текущую почту» вместо изменений |
| `factor` | string \| null | код 2FA |

Ответ: либо часть объекта аккаунта (сайт подмешивает его в `actor`: `username`, `display_name` и т. п.), либо `{ticket, ...}` — тогда нужен `POST /auth/account/confirm`.

## POST /auth/account/confirm

**[из кода]** Тело: всё, что вернулось с `ticket`, плюс `code`: `{ ...ticketObject, "code": string }`. Ответ — обновлённые поля аккаунта.

---

## GET /auth/sessions

Активные входы. **[живой ответ]**

```json
[
  {
    "id": "<session_id>",
    "device": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/15…",
    "client_type": "web",
    "created_at": "2026-12-09T09:54:28.587493+00:00",
    "expires_at": "2027-01-08T09:54:28.587493+00:00",
    "current": true
  }
]
```

`client_type` — `web` (есть и другие, например для Android-приложения; значения из кода не видны).

## DELETE /auth/sessions/{session_id}

**[из кода]** Завершить сессию. Если это текущая (`current:true`) — сайт считает, что вы вышли.

---

## Двухфакторная аутентификация

Все запросы **[из кода]**. Тело первого шага — подтверждение паролем:

```json
{ "current_password": "…", "factor": null }
```

| Запрос | Тело | Ответ |
|---|---|---|
| `POST /auth/2fa/setup` | `{current_password, factor}` | `{ "ticket", "secret", "image" }` — секрет и QR для приложения-аутентификатора |
| `POST /auth/2fa/enable` | `{ "ticket", "code" }` | `{ "backup_codes": [string] }` |
| `POST /auth/2fa/backup-codes` | `{current_password, factor}` | `{ "backup_codes": [string] }` — старые коды перестают работать, другие устройства выходят |
| `POST /auth/2fa/disable` | `{current_password, factor}` | — |

---

## QR-вход

**[из кода]**

### POST /auth/qr

С вошедшего устройства: выпустить одноразовый QR. Тело: `{ "factor": string | null }`. Ответ: `{ "image": string, ... }` — картинка QR. В QR зашит адрес `https://<сайт>/qr-login#<token>`, где `token` — 43 символа `[A-Za-z0-9_-]`.

### POST /auth/qr/consume

На новом устройстве (страница `/qr-login`): тело `{ "token": string }`. Ответ — объект как у `/auth/me`, сервер ставит cookie.

---

## Удаление аккаунта

**[из кода]** Два шага:

1. `POST /auth/account/delete` с `{ "current_password": string, "factor": string | null }` → `{ "ticket": string }` (код на почту).
2. `POST /auth/account/delete/confirm` с `{ "ticket": string, "code": string }` → аккаунт удалён **безвозвратно**, сайт сбрасывает кэш и уходит на `/login`.
