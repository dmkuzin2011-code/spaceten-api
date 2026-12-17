# Мессенджер

Общие правила — [README.md](general.md). Картинки во вложениях — [media.md](media.md).

Кто может: только вошедший. Без входа все `/chat/*` → `401 {"detail":"Sign in to continue."}` **[живой ответ]**.

Формы списка бесед, сообщений и `/chat/candidates` сверены с живыми ответами 17.12 (одна беседа, 25 сообщений). Запись и сокеты — **[из кода]** и **[из наших программ]**: spaceten web desktop и spaceten native с 14.12 держат на этом свой чат целиком.

---

## GET /chat/conversations

Список бесед. **[живой ответ 17.12]** **[из наших программ]**

Ответ — массив. Поля:

| Поле | Тип | |
|---|---|---|
| `id` | string (UUID) | id беседы (адрес `/messenger/{id}`) |
| `other_id` | string (UUID) | собеседник |
| `display_name`, `username`, `avatar_id` | string | собеседник |
| `verified`, `support_badge` | bool | собеседник, значок рядом с именем |
| `unread` | int | непрочитанных |
| `muted` | bool | уведомления выключены |
| `pinned` | bool | беседа закреплена |
| `from_them` | int | сколько сообщений от собеседника (сайт пишет «N from them») |
| `status` | string | статус профиля собеседника (настроение, песня); пустой → сайт пишет «status not set» |
| `version` | int | версия беседы; совпала с `cursor` из `…/messages` **[живой ответ 17.12]**. Сайт её не читает |

Сайт берёт этот список при открытии мессенджера и после смены `revision` в сокете сводки (см. ниже). Звук «пришло» — когда у не-заглушённой беседы вырос `unread`.

```js
const chats = await fetch("/api/v1/chat/conversations", { credentials: "same-origin" }).then(r => r.json());
const unread = chats.filter(c => c.unread && !c.muted);
```

## POST /chat/conversations

Открыть (или создать) беседу с человеком. **[из кода]**

Тело: `{ "user_id": string }`. Ответ: объект беседы, сайт использует `id` → переходит на `/messenger/{id}`. Можно вызывать повторно: страница `/messenger?user=<id или ник>` делает именно так.

Ограничение: собеседник может запретить личку (`message_policy` = `friends`/`none`) — тогда в беседе `conversation.can_send === false` и сайт пишет «This member has restricted new messages».

```js
const conv = await fetch("/api/v1/chat/conversations", {
  method: "POST", credentials: "same-origin",
  headers: { "Content-Type": "application/json", "X-SpaceTen-Request": "1" },
  body: JSON.stringify({ user_id: "<user_id>" }),
}).then(r => r.json());
```

## GET /chat/candidates

С кем начать беседу (страница `/messenger/new`). **[живой ответ]**

| Параметр | |
|---|---|
| `view` | `all`, `new`, `online` (сайт по умолчанию — `new`) |

Ответ — массив до 20 человек:

```json
[{ "id": "<user_id>", "username": "ник", "display_name": "имя", "verified": false, "support_badge": false, "avatar_id": "<media_id>", "online": true }]
```

---

## GET /chat/conversations/{id}/messages

Сообщения беседы. **[живой ответ 17.12]** **[из наших программ]**

| Параметр | |
|---|---|
| (нет) | последние сообщения |
| `before` | `position` — сообщения старше этой позиции (подгрузка истории; сайт берёт `next_before` из прошлого ответа). Чтобы показать сообщение с позицией `P`, сайт запрашивает `?before=P+1`. |
| `q` | поиск по тексту внутри беседы (поле сайта — до 120 символов); ответ того же вида, в `messages` — найденные, без удалённых |

Ответ:

```json
{
  "conversation": {
    "id": "<conversation_id>",
    "version": 123,
    "low_id": "<user_id>",
    "high_id": "<user_id>",
    "username": "ник",
    "display_name": "имя",
    "verified": false,
    "support_badge": false,
    "status": "статус собеседника",
    "avatar_id": "<media_id> | null",
    "other_id": "<user_id>",
    "pinned": false,
    "muted": false,
    "can_send": true
  },
  "messages": [
    {
      "id": "<message_id>",
      "client_id": "<uuid от отправителя> | null",
      "position": 41,
      "sender_id": "<user_id>",
      "body": "текст",
      "media": ["<media_id>"],
      "reply_to": "<message_id> | null",
      "reply_preview": { "sender_id": "…", "position": 40, "body": "…", "media_id": "…", "deleted": false },
      "reactions": [{ "account_id": "<user_id>", "reaction": "❤️" }],
      "pinned": false,
      "read": true,
      "created_at": "…",
      "edited_at": null,
      "deleted_at": null
    }
  ],
  "pins": [ /* закреплённые сообщения, те же объекты */ ],
  "cursor": 123,
  "next_before": 21
}
```

Пояснения:

- `low_id` и `high_id` — оба участника беседы (вы и собеседник), меньший id первым **[живой ответ 17.12]**. Сайт их не читает, собеседник — `other_id`.
- `messages` идут по возрастанию `position`; номера идут с пропусками **[живой ответ 17.12]**; сайт склеивает страницы по `id` и сортирует по `position`.
- `read` — для своих сообщений: прочитал ли собеседник («Read» / «Sent»).
- `client_id` — тот самый id, который отправитель передал в `POST`. По нему программа узнаёт своё сообщение, показанное сразу при отправке, и не рисует его дважды **[из наших программ]**. У старых сообщений может не быть.
- Сообщение может быть **одной картинкой с пустым `body`** (`body: ""`, `media: [id]`) — так мы шлём стикеры. В превью сайт пишет «Photo».
- Один и тот же `media_id` можно приложить к **нескольким** сообщениям, заново загружать не нужно **[из наших программ]**.
- `next_before` — `null`, когда старше ничего нет.
- `deleted_at` не пустой — сообщение удалено «для всех» (сайт его не показывает и не учитывает в «последнем сообщении»). Из списка оно не пропадает: приходит с пустым `body` и пустым `media`, `reply_to` при этом может остаться, а `reply_preview` — `null` **[живой ответ 17.12]**.
- `reply_preview` у сайта строится из сообщения как `{sender_id, position, body, media_id: media[0], deleted}`; от сервера приходит готовым (точная форма — по коду сайта; у сообщений без ответа — `null`).
- `cursor` — номер последнего события беседы; его передают в сокет беседы как `after` (см. ниже).
- `pins` приходит только без параметров; с `before` и `q` его нет **[живой ответ 17.12]** — тогда сайт берёт `pinned && !deleted_at` из `messages`.
- Само чтение **не** отмечает сообщения прочитанными (это отдельный `PATCH …/preferences {read_through}`).

```js
const d = await fetch(`/api/v1/chat/conversations/${id}/messages`, { credentials: "same-origin" }).then(r => r.json());
const older = await fetch(`/api/v1/chat/conversations/${id}/messages?before=${d.next_before}`).then(r => r.json());
const found = await fetch(`/api/v1/chat/conversations/${id}/messages?` + new URLSearchParams({ q: "привет" })).then(r => r.json());
```

## POST /chat/conversations/{id}/messages

Отправить сообщение. **[из кода]** **[из наших программ]**

| Поле | Тип | |
|---|---|---|
| `client_id` | string (UUID) | свой случайный id (`crypto.randomUUID()`), защита от двойной отправки — при повторе сайт шлёт тот же объект |
| `body` | string | до 8000 символов и 400 строк; может быть пустым, если есть `media` |
| `reply_to` | string \| null | id сообщения, на которое отвечаем |
| `media` | string[] | id картинок (до 4), загруженных через `POST /media` |

Пустое сообщение (нет текста и картинок) сайт не отправляет. После отправки сайт перечитывает `…/messages`.

```js
await fetch(`/api/v1/chat/conversations/${id}/messages`, {
  method: "POST", credentials: "same-origin",
  headers: { "Content-Type": "application/json", "X-SpaceTen-Request": "1" },
  body: JSON.stringify({ client_id: crypto.randomUUID(), body: "привет", reply_to: null, media: [] }),
});
```

## PATCH /chat/conversations/{id}/messages/{message_id}

Действие над сообщением. **[из кода]** Тело: `{ "action": string, ...параметры }`.

| `action` | Доп. поля | Что делает |
|---|---|---|
| `hide` | — | «Delete for me» — скрыть у себя |
| `delete` | — | «Delete for everyone» — удалить у обоих (своё сообщение) |
| `edit` | `body: string` | изменить текст своего сообщения (появляется `edited_at`) |
| `pin` | `pinned: bool` | закрепить / открепить сообщение в беседе |
| `react` | `reaction: string \| null` | поставить реакцию; `null` — снять свою. Сайт предлагает: ❤️ 👍 😂 😮 😢 🔥 👎 💯 |

После `hide`/`delete` сайт убирает сообщение из списка и убирает цитату из ответов на него; после `edit` — перечитывает беседу с начала.

```js
await fetch(`/api/v1/chat/conversations/${id}/messages/${mid}`, {
  method: "PATCH", credentials: "same-origin",
  headers: { "Content-Type": "application/json", "X-SpaceTen-Request": "1" },
  body: JSON.stringify({ action: "react", reaction: "🔥" }),
});
```

## PATCH /chat/conversations/{id}/preferences

Настройки беседы у себя. **[из кода]** Тело — одно из полей:

| Поле | Тип | Что делает |
|---|---|---|
| `read_through` | int | отметить прочитанным всё до этой `position` включительно. Сайт шлёт, когда пришло новое чужое сообщение и вкладка видима. |
| `pinned` | bool | закрепить беседу в списке |
| `muted` | bool | выключить уведомления |
| `clear` | `true` | «Clear for me» — очистить историю у себя |

Ответ сайт не читает — после запроса перечитывает беседу и список.

## DELETE /chat/conversations/{id}

**[из кода 15.12]** «Delete chat for both»: без тела. Беседа и **вся её история удаляются у обоих** участников, вернуть нельзя. Сайт спрашивает подтверждение, потом уходит на `/messenger`; `404` считает успехом (беседы уже нет).

Раньше вместо этого был `POST /chat/conversations/{id}/clear` с `{ "mode": "both" }` («Clear for both», **[из кода 09.12]**). В коде от 15.12 его нет; работает ли он ещё на сервере — не проверяли.

## Блокировка из чата

Кнопка «Block User» в меню беседы — `PUT /me/blocks/{conversation.other_id}`, см. [friends-relationships-blocks-favorites.md](friends-relationships-blocks-favorites.md).

---

## WebSocket

Адреса строятся так **[из кода]**:

```js
const u = new URL("/api/v1" + path, location.origin);
u.protocol = location.protocol === "https:" ? "wss:" : "ws:";
```

Авторизация — та же cookie (браузер шлёт её при рукопожатии сам; программа ставит `Cookie` и `Origin` сама). Без входа рукопожатие получает `403` с пустым телом **[живой ответ 15.12]**. Сообщения — JSON-строки.

### Сводка: `/api/v1/chat/ws?summary=true`

Открывается на всех страницах, пока пользователь вошёл. **[из кода]** **[из наших программ]**

От сервера:

```json
{ "type": "inbox", "revision": "12:34:…", "counts": { "messages": 0, "friends": 1, "relationships": 0, "activity": 0 } }
```

- `counts` — те же счётчики, что у `GET /notifications/summary` (может отсутствовать; тогда сайт сам дёргает `/notifications/summary`).
- `revision` — строка-версия «входящих». Если поменялись **первые два сегмента** (`revision.split(":", 2)`), сайт перечитывает `GET /chat/conversations`.
- Пока сокет жив и присылает `counts`, сайт не опрашивает `/notifications/summary`; если сокет упал — возвращается к опросу (через 1,5 с, далее раз в 60 с).

От клиента: `{"type":"ping"}` каждые **18 с**.

### Беседа: `/api/v1/chat/ws/{conversation_id}?typing=true[&after=<cursor>]`

Открывается на странице беседы. `after` — последний известный `cursor` (из `…/messages` или прошлых пакетов). **[из кода]**

От сервера:

```json
{ "type": "events", "cursor": 124, "events": [ { "kind": "message.delete", "message_id": "<message_id>" } ] }
{ "type": "typing", "active": true }
```

| `events[].kind` | Реакция сайта |
|---|---|
| `message.hide`, `message.delete` | убрать сообщение `message_id` из списка |
| `message.edit` | перечитать беседу заново |
| `conversation.preferences`, `conversation.clear` | перечитать беседу заново |
| прочие (новое сообщение и т. п.) | просто перечитать `…/messages` |

После любого пакета `events` сайт обновляет `cursor = max(cursor, packet.cursor)` и перечитывает сообщения.

`typing` — собеседник печатает (`active:true`) или перестал. Первый пакет `typing` от сервера означает, что сокет готов принимать «печатает» от нас.

От клиента:

- `{"type":"ping"}` каждые **8 с**;
- `{"type":"typing","active":true}` — не чаще раза в 1,8 с, пока пользователь набирает; `{"type":"typing","active":false}` — через 2,8 с тишины, при очистке поля, при скрытии вкладки.

Закрытие с кодом **1008** — беседа недоступна (нет доступа, блокировка), переподключаться не надо. В остальных случаях сайт переподключается с задержкой 350 мс × (0,8…1,2), удваивая до 12 с; при `offline` ждёт `online`.

```js
const ws = new WebSocket(`wss://${location.host}/api/v1/chat/ws?summary=true`);
ws.onmessage = e => {
  const p = JSON.parse(e.data);
  if (p.type === "inbox") console.log(p.revision, p.counts);
};
const ping = setInterval(() => ws.readyState === 1 && ws.send('{"type":"ping"}'), 18000);
ws.onclose = () => clearInterval(ping);
```
