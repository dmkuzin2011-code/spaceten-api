# Уведомления

Кто может: только вошедший (про себя).

---

## GET /notifications/summary

Счётчики для значков. **[живой ответ]** **[из наших программ]**

```json
{ "messages": 0, "friends": 1, "relationships": 0, "activity": 0 }
```

| Поле | |
|---|---|
| `messages` | непрочитанные личные сообщения |
| `friends` | новые заявки в друзья и т. п. |
| `relationships` | заявки «отношений» |
| `activity` | комментарии, ответы, лайки, упоминания, подписки |

То же самое приходит в WebSocket сводки (`{"type":"inbox","counts":{…}}`, см. [chat.md](chat.md#websocket)). Сайт опрашивает этот адрес, только если сокет не прислал `counts`: через 1,5 с после загрузки, при возвращении на вкладку и раз в 60 с.

```js
const c = await fetch("/api/v1/notifications/summary", { credentials: "same-origin" }).then(r => r.json());
```

## GET /notifications

Лента уведомлений. **[живой ответ]** **[из наших программ]**

| Параметр | |
|---|---|
| `category` | `activity`, `friends`, `relationships`; другое → `422`. Без него — не ошибка, а `200` с лентой той же формы **[живой ответ 17.12]**; отбирает ли сервер что-то сам, не видно: уведомление у нас было одно. Сайт передаёт всегда |
| `before` | курсор: значение `next_before` из прошлого ответа |

Ответ (имя отправителя заменено):

```json
{
  "items": [
    {
      "id": "138490",
      "category": "friends",
      "kind": "friend.request",
      "path": "/requests",
      "created_at": "2026-12-09T10:05:40.278982+00:00",
      "read_at": null,
      "seen_at": null,
      "username": "ник",
      "display_name": "имя",
      "verified": false,
      "support_badge": false,
      "actor_id": "<user_id>",
      "service_message": null
    }
  ],
  "next_before": null
}
```

| Поле | Тип | |
|---|---|---|
| `id` | string | id уведомления (число строкой) |
| `kind` | string | тип, см. таблицу ниже |
| `path` | string | куда вести по клику (маршрут сайта: `/requests`, `/blog/<id>#…` и т. п.) |
| `seen_at` | string \| null | показано в списке |
| `read_at` | string \| null | открыто (кликнуто) |
| `actor_id`, `username`, `display_name`, `verified`, `support_badge` | | кто это сделал |
| `avatar_id` | string \| null | аватар того, кто сделал (наша программа его использует; в живых ответах 09.12 и 17.12 этого поля не было) |
| `service_message` | string \| null | служебный текст (решение модерации и т. п.) — сайт показывает его вместо подписи |
| `next_before` | string \| null | курсор следующей страницы, `null` — больше нет |

**Чтение ленты ничего не отмечает** — сайт отдельно шлёт `POST /notifications/ack`.

Типы `kind` и подписи сайта **[из кода]**:

| `kind` | Подпись |
|---|---|
| `friend.request` | sent you a friend request |
| `friend.accepted` | accepted your friend request |
| `relationship.request` | sent you a relationship request |
| `relationship.accepted` | accepted your relationship request |
| `relationship.declined` | declined your relationship request |
| `mention` | mentioned you |
| `blog.subscribed` | subscribed to your blog |
| `<тип>.comment` (и прочие) | commented on your … |
| `<тип>.reply` | replied to your comment |
| `<тип>.liked` | liked your … |

`<тип>`: `blog` (blog entry), `bulletin`, `forum` (forum topic), `layout`, `profile`, `feed` (post).

```js
let { items, next_before } = await fetch("/api/v1/notifications?category=activity").then(r => r.json());
if (next_before) {
  const more = await fetch("/api/v1/notifications?category=activity&before=" + encodeURIComponent(next_before)).then(r => r.json());
}
```

## POST /notifications/ack

Отметить уведомления. **[из кода]**

Тело: `{ "ids": string[], "state": "seen" | "read" }`

- `seen` — сайт шлёт для всех `items` без `seen_at`, когда страница ленты открыта и видима;
- `read` — по клику на уведомление (и «прочитать все» — пачками по 100 id).

Пустой список сайт не отправляет.

```js
await fetch("/api/v1/notifications/ack", {
  method: "POST", credentials: "same-origin",
  headers: { "Content-Type": "application/json", "X-SpaceTen-Request": "1" },
  body: JSON.stringify({ ids: ["138490"], state: "read" }),
});
```

## GET /notifications/settings

**[живой ответ]**

```json
{ "messages": true, "friends": true, "relationships": true, "activity": true, "previews": true }
```

`previews` — «Show sender and message preview» (показывать отправителя и текст в push-уведомлениях).

## PUT /notifications/settings

**[из кода]** Тело — **все пять** полей (`messages`, `friends`, `relationships`, `activity`, `previews`) булевыми значениями. Страница `/settings/notifications`.
