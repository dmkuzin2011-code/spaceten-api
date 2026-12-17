# Друзья, «отношения», блокировки, избранные люди

Кто может: только вошедший. Все списки у аккаунта `nova` пустые, кроме одной входящей заявки в друзья — формы ответов ниже сняты с живых ответов **[живой ответ]**, тела изменений — **[из кода]**.

Карточка человека в списках — те же поля, что в `GET /people`: `id`, `username`, `display_name`, `verified`, `support_badge`, `avatar_id`, иногда `status`, `online`.

---

## Друзья

### GET /me/requests

Заявки в друзья. **[живой ответ]**

| Параметр | |
|---|---|
| `direction` | `incoming` (мне) или `outgoing` (мои), другое → `422`. **Без него ответ другой формы**: просто массив тех же карточек, без обёртки `{items, total, …}`; в нём пришла входящая заявка **[живой ответ 17.12]** (исходящих у нас не было). Сайт передаёт всегда |
| `page` | с 1 |

```json
{
  "items": [
    {
      "id": "<user_id>",
      "username": "ник",
      "display_name": "имя",
      "verified": false,
      "support_badge": false,
      "avatar_id": "<media_id>",
      "requester_id": "<user_id>",
      "created_at": "2026-12-09T10:05:40.278982+00:00"
    }
  ],
  "total": 1,
  "page": 1,
  "has_more": false
}
```

`id` — id **человека** (по нему и принимают заявку).

### PUT /me/friends/{user_id}

**[из кода]** Без тела. Смысл зависит от состояния:

- нет связи → отправить заявку (страница `/requests/add/:id`);
- есть входящая заявка → принять.

### DELETE /me/friends/{user_id}

**[из кода]** Без тела. Отменить свою заявку / отклонить входящую / удалить из друзей. После удаления друга сайт перечитывает всё про людей, ленты и чат (видимость могла поменяться).

Текущее состояние с конкретным человеком — поле `friendship` в `GET /people/{id}`: `null`, `"outgoing"`, `"incoming"`, `"accepted"`.

### Списки друзей

`GET /people/{id}/friends[?q=]` — см. [people-profile.md](people-profile.md#get-peopleidfriends).

```js
const inc = await fetch("/api/v1/me/requests?direction=incoming&page=1").then(r => r.json());
for (const p of inc.items) {
  await fetch("/api/v1/me/friends/" + p.id, { method: "PUT", credentials: "same-origin", headers: { "X-SpaceTen-Request": "1" } });
}
```

---

## Избранные люди

### GET /me/favorites

**[живой ответ: `[]`]** Массив карточек людей. Страница `/favs` показывает этот список и ниже — избранные layouts (`GET /entries?kind=layout&compact=true&mark=favorite`). Вкладка «Favorites» в мессенджере тоже берёт этот список.

### PUT /me/favorites/{user_id} — добавить

### DELETE /me/favorites/{user_id} — убрать

**[из кода]** Без тела. Текущее состояние — `favorite` в профиле человека. Избранное влияет на видимость записей блога с `visibility: "favorites"`.

---

## Блокировки

### GET /me/blocks

**[живой ответ: `[]`]** Массив карточек заблокированных. Аватары заблокированных сайт берёт не по `avatar_id`, а через `GET /api/v1/media/blocked-avatar/{user_id}` (см. [media.md](media.md)).

### PUT /me/blocks/{user_id} — заблокировать

### DELETE /me/blocks/{user_id} — разблокировать

**[из кода]** Без тела. Блокировка: человек не может писать вам, взаимодействовать и слать заявки. Сайт после любой операции с блокировками перечитывает всё (люди, ленты, `me`, чат). Блок из чата — то же самое с `conversation.other_id`.

```js
await fetch("/api/v1/me/blocks/" + userId, { method: "PUT", credentials: "same-origin", headers: { "X-SpaceTen-Request": "1" } });
```

---

## «Отношения» (relationship roles)

Подтверждённые обеими сторонами роли, которые показываются в профиле («Partner», «Rival» …).

### GET /me/relationships

**[живой ответ: `[]`]** Массив. Поля, которые читает сайт **[из кода]**: поля человека + `label` (роль), `accepted` (bool), `recipient_id` (кому отправлена заявка). Сайт делит список на три части:

- входящие: `!accepted && recipient_id == я`;
- активные: `accepted`;
- отправленные: `!accepted && recipient_id != я`.

Подтверждённые роли видны всем в `relationships[]` профиля.

### POST /me/relationships

**[из кода]** Запросить роль (страница `/relationships/request/:id`).

```json
{ "user_id": "<user_id>", "label": "Partner" }
```

Готовые роли: `Partner`, `Close bond`, `Rival`, `Mentor`, `Creator/Supporter`, `Collaborator`; либо своя строка до 35 символов. Себе запросить нельзя (сайт уводит на `/relationships`).

### PUT /me/relationships/{id} — принять входящую

### DELETE /me/relationships/{id} — отклонить / закончить / отменить

**[из кода]** Без тела. `id` — id элемента из `GET /me/relationships` (сайт берёт его поле `id`). Окончание отношений снимает роль с обоих профилей. Получатель видит уведомления `relationship.request`, `relationship.accepted`, `relationship.declined`.
