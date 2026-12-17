# Люди и профиль

Общие правила — [README.md](general.md). Друзья, блокировки, избранное — [friends-relationships-blocks-favorites.md](friends-relationships-blocks-favorites.md). Что из HTML/CSS профиля реально отображается — [site-limits.md](site-limits.md).

---

## GET /people

Список и поиск людей. **[живой ответ]** Кто может: любой (сайт вызывает и без входа — блок «Cool New People» на главной).

| Параметр | Тип | По умолчанию | |
|---|---|---|---|
| `view` | `all` \| `new` \| `online` | `all` | `online` — только кто сейчас в сети |
| `q` | string | — | поиск по нику/имени, до 80 символов (81 → `422`) |
| `page` | int 1…1000 | 1 | вне границ → `422` |
| `limit` | int 1…48 | 24 | больше 48 → 422 |

Сайт использует: главная — `?limit=4`; «Browse» — `view,q,page,limit=20`; поиск — `q,page,limit=48`.

Ответ — массив **(без обёртки)**:

```json
[
  {
    "id": "<user_id>",
    "username": "ник",
    "display_name": "имя",
    "verified": false,
    "support_badge": false,
    "created_at": "2026-12-09T10:18:57.731867+00:00",
    "avatar_id": "<media_id>",
    "status": "",
    "online": true
  }
]
```

`avatar_id` может быть `null`. Картинка — `GET /api/v1/media/{avatar_id}` (см. [media.md](media.md)). «Есть следующая страница» сайт определяет как `длина == limit`.

```js
const people = await fetch("/api/v1/people?" + new URLSearchParams({ q: "nova", limit: 10 })).then(r => r.json());
```

---

## GET /people/{id_or_username}

Полный профиль. **[живой ответ]** **[из наших программ]** Кто может: любой; закрытый (`private:true`) профиль чужим, по всей видимости, отдаёт ошибку 403/404 (сайт обрабатывает эти коды).

Параметры:

| Параметр | |
|---|---|
| `count_view=true` | **засчитать просмотр** (увеличивает `views_count`). Сайт ставит его, когда открыт чужой профиль. Для превью, ботов и редакторов — не ставить. |

Ответ (аккаунт `nova`, пустой профиль):

```json
{
  "id": "3f2504e0-4f89-41d3-9a0c-0305e82c3301",
  "username": "nova",
  "display_name": "nova",
  "verified": false,
  "support_badge": false,
  "verification_reason": null,
  "created_at": "2026-12-09T09:48:01.519512+00:00",
  "status": "",
  "about": "",
  "interests": "",
  "private": false,
  "sensitive_content": false,
  "avatar_id": null,
  "legacy_html": false,
  "comment_policy": "none",
  "identity_label": "",
  "intro": "",
  "mood": "",
  "meet": "",
  "html_css_code": "",
  "views_count": 2,
  "interests_general": "",
  "interests_music": "",
  "interests_movies": "",
  "interests_television": "",
  "interests_books": "",
  "interests_heroes": "",
  "early_member": false,
  "early_app_user": false,
  "friend_count": 0,
  "comment_count": 0,
  "friendship": null,
  "favorite": false,
  "can_comment": true,
  "theme_media": [],
  "links": [],
  "relationships": []
}
```

| Поле | Тип | Что это |
|---|---|---|
| `status` | string | «чем занят» (до 280) |
| `mood` | string | настроение (до 60) |
| `intro` | string | «You» — пара слов о себе (до 120) |
| `identity_label` | string | строка «Identity:» под именем |
| `about` | string | блок «About me» (HTML разрешён, до 6000 / 200 строк) |
| `meet` | string | «Who I'd like to meet» (HTML, до 6000 / 200 строк) |
| `interests_general`, `_music`, `_movies`, `_television`, `_books`, `_heroes` | string | интересы (HTML, до 3000 / 120 строк каждое) |
| `interests` | string | старое общее поле интересов (сайт его не редактирует) |
| `html_css_code` | string | «HTML/CSS Code» профиля (до 24000 / 800 строк) |
| `legacy_html` | bool | признак старого импортированного оформления |
| `private` | bool | профиль только для друзей |
| `comment_policy` | string | `everyone` / `friends` / `none` |
| `can_comment` | bool | может ли **текущий** пользователь писать комментарий в этот профиль; без входа всегда `false`, даже при `comment_policy: "everyone"` **[живой ответ 17.12]** |
| `friendship` | `null` \| `"accepted"` \| `"outgoing"` \| `"incoming"` | отношение текущего пользователя к этому человеку |
| `favorite` | bool | этот человек у текущего пользователя в избранном |
| `early_member` | bool | значок «First 100 Users» |
| `early_app_user` | bool | значок раннего пользователя приложения **[живой ответ 15.12]** |
| `sensitive_content` | bool | владелец пометил профиль как «чувствительный»: сайт сначала показывает предупреждение и до согласия не грузит остальное **[живой ответ 15.12]** |
| `verification_reason` | string \| null | подпись к галочке |
| `views_count`, `friend_count`, `comment_count` | int | |
| `theme_media` | string[] | id картинок, загруженных для темы профиля (адрес: `/api/v1/media/{id}`), не больше 12 |
| `links` | `{id, label, url}[]` | ссылки на другие сайты |
| `relationships` | object[] | подтверждённые «роли отношений»: `id`, `label`, `username`, `display_name`, `avatar_id`, `verified`, `support_badge` **[живой ответ 15.12]**. `id` — это id самой роли, а не человека: `GET /people/{этот id}` → `404` **[живой ответ 17.12]**. Для ссылки на человека нужен `username` |

Какой вид профиля рисует сайт: если `html_css_code` не пуст **или** в `about`/`meet`/интересах есть `<style`, `<iframe` или атрибуты `style=`/`id=`/`class=` — «layout»-режим (вся разметка в Shadow DOM, см. [site-limits.md](site-limits.md)); иначе — классический профиль.

```js
const p = await fetch("/api/v1/people/" + encodeURIComponent("nova")).then(r => r.json());
```

---

## GET /people/{id}/friends

Друзья человека. **[живой ответ]** **[из наших программ]**

| Параметр | |
|---|---|
| `q` | поиск среди друзей (страница `/friends/:id/search/:query`) |
| `limit` | **игнорируется**: с `limit=2` и `limit=500` пришли все друзья (41) **[живой ответ 15.12]**. Наши программы передают его зря — обрезать надо у себя |

Ответ — массив карточек: `id`, `username`, `display_name`, `verified`, `support_badge`, `avatar_id`, `online`; полей `status` и `created_at`, в отличие от `/people`, **нет** **[живой ответ 15.12]**.

---

## PATCH /me/profile

Изменить свой профиль. **[из кода]** **[из наших программ]** (spaceten studio заливает тему, web desktop меняет `mood`). Кто может: вошедший, только себя.

Тело — **любое подмножество** полей; сайт шлёт только изменившиеся.

| Поле | Тип | Где на сайте |
|---|---|---|
| `html_css_code` | string | /edit_profile → «HTML/CSS Code» |
| `about`, `meet` | string | /edit_profile → Blurbs |
| `interests_general`, `interests_music`, `interests_movies`, `interests_television`, `interests_books`, `interests_heroes` | string | /edit_profile → Interests |
| `identity_label` | string | /edit_profile |
| `status` (≤280), `mood` (≤60), `intro` (≤120) | string | /edit_status |
| `avatar_id` | string (UUID) \| `null` | /edit_photo: id загруженной картинки (см. [media.md](media.md)); `null` — убрать фото |
| `private` | bool | /settings → Privacy (`true` = «только друзья») |
| `sensitive_content` | bool | /edit_profile, галочка «чувствительный» профиль **[из кода 15.12]** |
| `show_presence` | bool | /settings → Privacy |
| `comment_policy` | `everyone` \| `friends` \| `none` | /settings → Privacy |
| `message_policy` | `everyone` \| `friends` \| `none` | /settings → Privacy |

Ответ — обновлённый профиль (как `GET /people/{id}`, содержит `id`). Сайт подмешивает его в кэш всех `/people/…` этого человека.

Особенности:

- Переводы строк сайт перед сравнением нормализует (`\r\n` → `\n`).
- Если в редакторе вставляют чистый CSS без тегов, сайт оборачивает его в `<style>…</style>`.
- Из встроенного редактора (`/edit_profile?embed=app`) сайт добавляет заголовок `X-SpaceTen-Profile-Editor: 1`.
- Лимиты длины проверяются на клиенте (символы и строки) — см. [site-limits.md](site-limits.md#лимиты-полей); сервер, по всей видимости, проверяет те же лимиты.

```js
await fetch("/api/v1/me/profile", {
  method: "PATCH", credentials: "same-origin",
  headers: { "Content-Type": "application/json", "X-SpaceTen-Request": "1" },
  body: JSON.stringify({ mood: "happy", status: "coding" }),
}).then(r => r.json());
```

---

## PUT /me/links

Заменить **весь** список ссылок. **[из кода]**

Тело: `{ "links": [ { "label": string, "url": string } ] }`

Правила сайта:

- Платформы с готовыми полями: Instagram, YouTube, Twitch, TikTok, Reddit, Dribbble, Spotify, Twitter, Tumblr, Facebook, GitHub, Snapchat, Pinterest, SoundCloud. Для большинства можно ввести ник — сайт приклеит префикс (`https://www.instagram.com/`, `https://www.tiktok.com/@`, `https://www.reddit.com/u/`, `https://github.com/` …) и проверит, что домен совпадает.
- Своя ссылка: любой `label`, не совпадающий с названием платформы, и `url`, начинающийся с `http://` или `https://`.
- Сайт отправляет старые «свои» ссылки + новые: чтобы не потерять ссылки, сначала прочитайте `links` из профиля.

## DELETE /me/links/{link_id}

**[из кода]** Убрать одну ссылку (`id` из `links[]`).

---

## PUT /me/profile/theme-media/{media_id}

Добавить загруженную картинку в набор «Theme images» профиля. **[из кода]** Сначала картинка загружается через `POST /media` (см. [media.md](media.md)), затем её id прикрепляется сюда. Лимит — 12 картинок. Эти картинки «следуют видимости профиля» — их можно ставить в CSS/HTML профиля по адресу `/api/v1/media/{id}`.

## DELETE /me/profile/theme-media/{media_id}

**[из кода]** Открепить картинку темы.

```js
// загрузить и прикрепить картинку темы
const id = await uploadImage(file);           // см. media.md
await fetch("/api/v1/me/profile/theme-media/" + id, {
  method: "PUT", credentials: "same-origin", headers: { "X-SpaceTen-Request": "1" },
});
```

---

## Действия на странице чужого профиля

Кнопки контакт-бокса и куда они ведут **[из кода]**:

| Кнопка | Запрос |
|---|---|
| Add to Friends / Cancel Request / Accept Request / Remove Friend | `PUT /me/friends/{id}` или `DELETE /me/friends/{id}` (по `friendship`) |
| Add to Favorites / Remove | `PUT`/`DELETE /me/favorites/{id}` |
| Send Message / Instant Message | `POST /chat/conversations {user_id}` → переход на `/messenger/{conversation.id}` |
| Block User | страница `/block_user?id={id}` → `PUT /me/blocks/{id}` |
| Report | страница `/report/profile/{id}` |
| Add relationship | страница `/relationships/request/{id}` → `POST /me/relationships` |
| Forward to Friend | только копирует адрес профиля |

Подробно — [friends-relationships-blocks-favorites.md](friends-relationships-blocks-favorites.md).

## Что ещё загружает страница профиля

**[из кода]** `/profile/:id` делает параллельно:

- `GET /people/{id}?count_view=true` (если это не вы сами);
- `GET /people/{id}/friends`;
- `GET /entries?kind=blog&compact=true&author={id}`;
- `GET /entries?kind=bulletin&compact=true&author={id}`;
- `GET /people/{id}/comments?threaded=true&page=1` (+ `&profile_preview=true` в кратком виде).
