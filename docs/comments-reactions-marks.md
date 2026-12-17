# Комментарии, реакции, лайки и избранное публикаций

Комментарии есть у двух видов страниц:

- **профиль** — `/people/{user_id}/comments`;
- **публикация** (блог, бюллетень, тема форума, layout) — `/entries/{entry_id}/comments`.

Действия над отдельным комментарием — через `/comments/{comment_id}`.

---

## GET /people/{id}/comments и GET /entries/{id}/comments

**[живой ответ]** **[из наших программ]** Кто может: любой, кому видна страница.

Два режима:

### Плоский список (без `threaded`)

spaceten studio берёт `GET /people/{id}/comments?limit=5`. Ответ — массив комментариев **целиком: `limit` игнорируется**, страниц нет (`limit=2` вернул все 5) **[живой ответ 15.12]**. Поля те же, что в ветках, но без `reply_to_name`; ветку собирать по `parent_id`.

### Ветки (`?threaded=true&page=N`) — так делает сайт

| Параметр | |
|---|---|
| `threaded=true` | ответ ветками |
| `page` | страница веток (с 1; сайт листает до 1000) |
| `thread_id` | раскрыть одну ветку целиком (вместе с `page` — страница ответов этой ветки). Ответ той же формы, в `threads` одна ветка; `total` по-прежнему считает все комментарии страницы **[живой ответ 17.12]** |
| `profile_preview=true` | краткая выдача для профиля, когда видны не все комментарии |

Ответ (комментарии к бюллетеню, чужие данные заменены):

```json
{
  "threads": [
    {
      "root": {
        "id": "<comment_id>",
        "author_id": "<user_id>",
        "parent_id": null,
        "pinned": false,
        "body": "текст",
        "created_at": "2026-12-09T00:07:44.685557+00:00",
        "edited_at": null,
        "username": "ник",
        "display_name": "имя",
        "verified": false,
        "support_badge": false,
        "avatar_id": "<media_id>",
        "editable_until": "2026-12-09T00:37:44.685557+00:00",
        "media": [],
        "reply_to_name": null,
        "reactions": {},
        "my_reaction": null
      },
      "replies": [],
      "reply_count": 0
    }
  ],
  "has_more": false,
  "total": 28
}
```

| Поле | Тип | |
|---|---|---|
| `threads[].root` | комментарий | первый комментарий ветки |
| `threads[].replies` | комментарий[] | показанные ответы. Не все: в проверенных ветках приходило не больше 3 **[живой ответ 17.12]** — сравнивайте с `reply_count`, остальные через `thread_id` |
| `threads[].reply_count` | int | всего ответов в ветке |
| `has_more` | bool | есть следующая страница веток |
| `total` | int | всего комментариев к профилю или публикации (с ответами), на всех страницах |
| `parent_id` | string \| null | на какой комментарий ответ |
| `reply_to_name` | string \| null | имя того, кому отвечают; у `root` — `null` |
| `pinned` | bool | закреплён автором публикации |
| `reactions` | `{ "<эмодзи>": count }` | счётчики реакций |
| `my_reaction` | string \| null | моя реакция |
| `editable_until` | string | до какого времени автор может править (≈30 мин) |
| `media` | string[] | id картинок |

```js
const page1 = await fetch(`/api/v1/entries/${entryId}/comments?threaded=true&page=1`).then(r => r.json());
const fullThread = await fetch(`/api/v1/entries/${entryId}/comments?threaded=true&thread_id=${rootId}&page=1`).then(r => r.json());
```

## POST /people/{id}/comments и POST /entries/{id}/comments

Написать комментарий или ответ. **[из кода]** Кто может: вошедший, если разрешено (`can_comment` у профиля — зависит от `comment_policy` владельца; у публикации — `allow_comments`, у темы форума — не `closed`). Действует общий лимит комментариев (задаёт админ).

| Поле | Тип | |
|---|---|---|
| `body` | string | до 10000 символов и 400 строк; может быть пустым, если есть картинка |
| `media` | string[] | до 4 id картинок (`POST /media`) |
| `parent_id` | string \| null | id комментария, на который отвечаем; `null` — новая ветка |

**С 14.12.2026 форум требует капчу** на каждый ответ и комментарий в теме (`requireCaptcha: kind === "forum"` в `community-*.js`, без неё сервер отвечает «Complete the CAPTCHA.»): капча `GET /auth/captcha`, в тело добавляются `captcha_id` и `captcha`, форма шлёт `{ body, media, parent_id, captcha_id, captcha }`. Капча одноразовая — после любой попытки берётся новая. Блоги, бюллетени и стены профилей капчу у комментариев не просят. **[из кода]**, проверено по ошибке на живом сайте.

После отправки сайт генерирует в окне событие `spaceten:comment-posted` (по нему перезагружаются картинки, которые не догрузились).

```js
await fetch(`/api/v1/people/${userId}/comments`, {
  method: "POST", credentials: "same-origin",
  headers: { "Content-Type": "application/json", "X-SpaceTen-Request": "1" },
  body: JSON.stringify({ body: "привет!", media: [], parent_id: null }),
});
```

## PATCH /comments/{id}

**[из кода]** Изменить свой комментарий до `editable_until`. Тело: `{ "body": string, "media"?: string[] }` — `media` (полный новый список, до 4) сайт шлёт, только если набор картинок изменился **[из кода 15.12]**. Капча при правке не нужна и на форуме.

## GET /comments/{id}

**[из кода 15.12]** Один комментарий — сайт берёт его для отдельной страницы правки (`?edit=<id>` в режиме приложения). Кто может: только вошедший, без входа `401` **[живой ответ 15.12]**; на чужие комментарии — `404 "Comment not found."`, хотя в списках они видны **[живой ответ 17.12]** (проверено на двух). Чужое читать списком. Ответ — комментарий плюс `profile_id` или `entry_id` (где он написан).

## DELETE /comments/{id}

**[из кода]** Кто может:

- автор комментария или владелец страницы (профиля/публикации) — без тела;
- модератор/админ — `{ "reason": string }` (до 2000; показывается автору).

## PUT/DELETE /entries/{entry_id}/comments/{comment_id}/pin

**[из кода]** Закрепить / открепить комментарий. Кто может: автор публикации (кнопка есть на записях блога и бюллетенях). Без тела. После закрепления сайт переходит на первую страницу комментариев.

---

## PATCH /comments/{id}/reaction

Реакция на комментарий. **[из кода]**

Тело: `{ "reaction": string | null }` — эмодзи или `null`, чтобы снять. Набор на сайте:

| Эмодзи | Название |
|---|---|
| ❤️ | Love |
| 👍 | Like |
| 😂 | Laugh |
| 😮 | Surprised |
| 😢 | Sad |
| 🔥 | Fire |
| 👎 | Dislike |
| 💯 | Hundred |

Повторный выбор той же реакции сайт превращает в `null` (снять).

Ответ: `{ "reactions": {"❤️": 2, …}, "my_reaction": "❤️" | null }` — сайт подставляет его во все списки, где есть этот комментарий.

```js
const r = await fetch(`/api/v1/comments/${cid}/reaction`, {
  method: "PATCH", credentials: "same-origin",
  headers: { "Content-Type": "application/json", "X-SpaceTen-Request": "1" },
  body: JSON.stringify({ reaction: "🔥" }),
}).then(r => r.json());
```

---

## Отметки публикаций: лайк и избранное

### PUT /entries/{id}/marks/{mark}

### DELETE /entries/{id}/marks/{mark}

**[из кода]** `mark` = `like` или `favorite`. Без тела. Поставить / снять. Текущие отметки — поле `my_marks` публикации, количество лайков — `likes`.

На сайте сейчас кнопки есть у layouts («Like (N)», «Add to Favorites»), а страница `/favs/add?type=layout&id=…` ставит `favorite`. Избранные layouts — `GET /entries?kind=layout&compact=true&mark=favorite` **[живой ответ: `[]`]**.

```js
await fetch(`/api/v1/entries/${id}/marks/like`, {
  method: "PUT", credentials: "same-origin", headers: { "X-SpaceTen-Request": "1" },
});
```

Лайки и комментарии попадают автору в уведомления категории `activity` (`blog.liked`, `layout.comment` и т. п., см. [notifications.md](notifications.md)).
