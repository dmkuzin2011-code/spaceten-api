# Layouts — каталог готовых оформлений профиля

Layout — это публикация `kind: "layout"` в общем ресурсе `/entries` (см. [entries-blog-bulletins-forum.md](entries-blog-bulletins-forum.md)). В `body` лежит HTML/CSS-код оформления, в `media` — скриншоты, в `tags` — теги.

Страницы сайта: `/layouts` (= popular), `/layouts/popular`, `/layouts/recent`, `/layouts/mine`, `/layouts/favorites`, `/layouts/tag/:tag`, `/layouts/share` (форма публикации), `/layouts/:id`, `/layouts/:id/comments`.

---

## Список: GET /entries?kind=layout

**[живой ответ]**

Сайт собирает параметры так **[из кода]**:

```js
const q = new URLSearchParams({ kind: "layout", compact: "true", page: String(page), view: recent ? "recent" : "popular" });
if (mine && me) q.set("author", me.id);   // /layouts/mine
if (favorites) q.set("mark", "favorite"); // /layouts/favorites
if (tag) q.set("tag", tag);               // /layouts/tag/:tag
fetch("/api/v1/entries?" + q);
```

Элемент — как в ленте публикаций, с непустыми `media` и `tags`:

```json
{
  "id": "<entry_id>",
  "author_id": "<user_id>",
  "kind": "layout",
  "title": "round/circular profile picture (plus optional spinning code!)",
  "visibility": "public",
  "likes": 26,
  "comment_count": 0,
  "my_marks": [],
  "editable_until": null,
  "media": ["<media_id>"],
  "tags": ["layout", "…"],
  "preview": "",
  "username": "ник", "display_name": "имя", "avatar_id": "<media_id>",
  "created_at": "2026-12-05T10:45:11.934605+00:00"
}
```

Превью-картинка в каталоге — `GET /api/v1/media/{media[0]}`.

## Один layout: GET /entries/{id}?kind=layout

**[из кода]** (тот же ответ, что у любой публикации; `body` — код). Сайт показывает кнопки «Copy code» и «Use on my profile» → `/edit_profile?layout=<id>`.

Что делает `/edit_profile?layout=<id>` **[из кода]**: читает `GET /entries/{id}?kind=layout` и **дописывает** его `body` в конец поля `html_css_code` (через пустую строку; голый CSS без тегов оборачивается в `<style>`), если влезает в лимит 24000 символов / 800 строк. Сохранение — обычный `PATCH /me/profile`.

## GET /layout-tags

Облако тегов. **[живой ответ]**

```json
[{ "label": "layout", "count": 16 }]
```

(в ответе было 25 тегов). Сайт кэширует 60 с.

## Публикация: POST /entries (kind=layout)

**[из кода]** Страница `/layouts/share`.

```json
{
  "kind": "layout",
  "title": "до 160 символов",
  "body": "<style>…</style> до 24000 символов / 800 строк",
  "visibility": "public",
  "allow_comments": true,
  "media": ["<media_id>"],
  "tags": ["dark", "aero"]
}
```

- `visibility`: `public`, `friends`, `private`.
- `tags`: до 12, в нижнем регистре, без повторов. Сайт предлагает галочками готовые: music, autoplay, layout, gif, cute, simple, song, emo, black, pink, loop, 2000s, scene, red, animation, blue, layouts, white, dark, goth, green, purple, 90s, glitter, blingee, profile, cyber, neon, grid, stars, dreamy, soft, terminal, hacker, tech, ice, classic, vampire, velvet, pixel, stickers, bright, minimal, notebook, clean, readable, stage, windows, win7, winxp, xp, luna, aero, glass, japan, kawaii, sakura, pastel, fps, tactical, shooter, dust, doom, hell, metal, arcade, vaporwave, dungeon, rpg, fantasy, space, crt, loader, effect, rain, blood, moon, rose, diary, static, noise, graveyard, magazine, dashboard, sidebar, masonry, hero, cards, split, nostalgia, blinkies, stamps, vhs, glitch, scenecore; плюс поле «Other tags» через запятую.
- `media`: скриншоты, загруженные через `POST /media` по одному (см. [media.md](media.md)).
- Капча для layouts не нужна (15.12 по-прежнему так, хотя у остальных публикаций она обязательна).

## Изменение и удаление

- `PATCH /entries/{id}` с `{ title, body, visibility, allow_comments }` — только автор (теги и картинки после публикации сайт не меняет).
- `DELETE /entries/{id}` — автор; модератор — с `{ "reason": string }`.

## Лайк и избранное

`PUT`/`DELETE /entries/{id}/marks/like`, `PUT`/`DELETE /entries/{id}/marks/favorite` — см. [comments-reactions-marks.md](comments-reactions-marks.md#отметки-публикаций-лайк-и-избранное).

## Жалоба

Ссылка «Report» → `/report/layout/{id}` → `POST /reports` с `entry_id` (см. [reports.md](reports.md)).

## Комментарии

`/entries/{id}/comments` — как у любой публикации.

```js
// топ-5 популярных layouts с тегом aero
const list = await fetch("/api/v1/entries?kind=layout&compact=true&view=popular&tag=aero&page=1").then(r => r.json());
```
