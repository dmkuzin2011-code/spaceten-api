# Публикации: блог, бюллетени, форум

Все публикации — один ресурс `/entries` с полем `kind`:

| `kind` | Что это | Страницы сайта |
|---|---|---|
| `blog` | запись блога | `/blog`, `/blog/:id`, `/create_blog`, `/manage_blog` |
| `bulletin` | бюллетень (живёт 1/5/10 дней) | `/bulletins`, `/bulletin/:id`, `/create_bulletin` |
| `forum` | тема форума | `/forum`, `/forum/topic/:id`, `/forum/new_topic` |
| `layout` | готовое оформление профиля | `/layouts` — см. [layouts.md](layouts.md) |

Комментарии к публикациям и лайки/избранное — [comments-reactions-marks.md](comments-reactions-marks.md).

---

## GET /entries

Лента публикаций. **[живой ответ]** Кто может: любой (без входа тоже — проверено).

| Параметр | Тип | |
|---|---|---|
| `kind` | `blog` \| `bulletin` \| `forum` \| `layout` | **обязателен** (без него 422) |
| `compact` | `true` | краткий вид: вместо `body` приходит `preview` (сайт всегда ставит) |
| `page` | int 1…1000 | по 20 штук; `limit` **игнорируется** |
| `view` | `popular` \| `recent` | `popular` — «Top»; другое → `422` |
| `author` | user id | публикации человека; только UUID, ник → `422` **[живой ответ 15.12]** |
| `category` | category id | раздел (блог, форум, с 15.12 и бюллетени); только UUID |
| `tag` | string | тег (layouts) |
| `mark` | `like` \| `favorite` | только отмеченные мной (сайт берёт `favorite` у layouts); без входа `401` |
| `closed` | `true` | закрытые темы форума (вкладка «closed») |
| `subscribed_only` | `true` | блоги, на которые я подписан (`/blog?view=subscriptions`) |
| `friends_only` | `true` | бюллетени друзей (`/bulletins?view=friends`) |

`subscribed_only` и `friends_only` без входа — `401` **[живой ответ 15.12]**.

Ответ — массив до 20 объектов. Пример (`kind=blog&compact=true`, данные автора заменены):

```json
[
  {
    "id": "<entry_id>",
    "author_id": "<user_id>",
    "kind": "blog",
    "title": "заголовок",
    "visibility": "public",
    "category_id": null,
    "created_at": "2026-12-09T10:20:11.554382+00:00",
    "updated_at": "2026-12-09T10:20:11.554382+00:00",
    "closed": false,
    "pinned": false,
    "pinned_until": null,
    "expires_at": null,
    "allow_comments": true,
    "username": "ник",
    "display_name": "имя",
    "verified": false,
    "support_badge": false,
    "avatar_id": "<media_id>",
    "category_name": null,
    "category_slug": null,
    "likes": 0,
    "comment_count": 0,
    "my_marks": [],
    "editable_until": "2026-12-09T10:50:11.554382+00:00",
    "media": [],
    "tags": [],
    "preview": "начало текста…"
  }
]
```

| Поле | Тип | |
|---|---|---|
| `visibility` | string | `public`, `friends`, `favorites`, `link_only`, `private` |
| `pinned`, `pinned_until` | bool, string \| null | закреплено модератором; `pinned_until` — до какого времени (сайт сам перечитывает ленту, когда срок проходит) |
| `expires_at` | string \| null | когда бюллетень исчезнет |
| `editable_until` | string \| null | до какого времени автор может править: ровно 30 минут от `created_at` у блогов и бюллетеней; у тем форума и layouts — `null` (без срока). Срок меняет админ |
| `my_marks` | string[] | мои отметки: `like`, `favorite` |
| `likes`, `comment_count` | int | `comment_count` бывает больше, чем комментариев отдаёт сервер: у двух тем форума 17 против 16 и 15 против 12, и с входом, и без **[живой ответ 17.12]**. Сколько их видно на самом деле — `total` в [комментариях](comments-reactions-marks.md) |
| `media` | string[] | id картинок |
| `tags` | string[] | теги (у layouts) |
| `preview` | string | только при `compact=true`: начало текста, до 250 символов. У `forum` и `layout` всегда пустая строка, даже когда текст есть **[живой ответ 17.12]**. Знаки оформления остаются как есть, конец может оборваться посреди выделения |
| `category_name`, `category_slug` | string \| null | |

Без `compact` ответ того же вида, но вместо `preview` — полный `body`, `theme_css` и `legacy_html`, то есть те же поля, что у `GET /entries/{id}` **[живой ответ 17.12]**.

```js
const blogs = await fetch("/api/v1/entries?" + new URLSearchParams({ kind: "blog", compact: "true", page: 1 })).then(r => r.json());
const mine  = await fetch(`/api/v1/entries?kind=bulletin&compact=true&author=${me.id}`).then(r => r.json());
```

Что берёт главная `/home` **[из кода]**: `kind=blog&compact=true&author=<я>`, `kind=blog&compact=true&subscribed_only=true`, `kind=bulletin&compact=true&author=<я>`.

## GET /entries/{id}

Одна публикация. **[живой ответ]**

| Параметр | |
|---|---|
| `kind` | сайт всегда передаёт тип (`?kind=bulletin`); если тип не совпал, сайт показывает «не найдено» |

Ответ — полный объект: все поля из ленты (кроме `preview`) плюс:

| Поле | Тип | |
|---|---|---|
| `body` | string | полный текст, как его написал автор: с переводами строк и знаками оформления (`**`, `\|\|`…, см. [ниже](#оформление-текста)), в блоге может быть и HTML. Оформление рисует сама страница |
| `theme_css` | string | CSS темы записи блога (пусто у остальных) |
| `legacy_html` | bool | импортированная старая запись |

```js
const e = await fetch(`/api/v1/entries/${id}?kind=blog`).then(r => r.json());
```

## POST /entries

Создать публикацию. **[из кода]** Кто может: вошедший; действуют лимиты публикаций (N штук за M минут, задаёт админ) и запреты модерации на тип публикации.

Тело:

| Поле | Тип | Для | |
|---|---|---|---|
| `kind` | string | все | `blog`, `bulletin`, `forum`, `layout` |
| `title` | string | все | «Subject», до 150 (у layout — до 160) |
| `body` | string | все | блог — до 24000 / 800 строк; бюллетень и форум — до 10000 / 400 строк |
| `visibility` | string | blog, bulletin, layout | блог: `public`, `friends`, `favorites`, `link_only`, `private`; бюллетень: `public`, `friends`, `private`; форум — сайт шлёт `"public"` |
| `allow_comments` | bool | blog, bulletin, layout | форуму сайт это поле не шлёт |
| `theme_css` | string | blog | CSS оформления записи, до 16000 / 600 строк |
| `category_id` | string \| null | blog, bulletin, forum | из `GET /categories/{kind}`; у форума обязателен (в форме), у блога и бюллетеня можно `null` |
| `lifespan` | int | bulletin | дней жизни: 1, 5 или 10 |
| `media` | string[] | blog, bulletin, layout | до 4 картинок у блога и бюллетеня (id из `POST /media`); блог — с 15.12. С картинками `body` может быть пустым |
| `tags` | string[] | layout | до 12, в нижнем регистре |
| `captcha_id`, `captcha` | string | **blog, bulletin, forum при создании** | капча `GET /auth/captcha` обязательна (форум — **[из кода 15.12]**); при правке не нужна, у layout не нужна |

Ответ — созданный объект; сайт берёт `id`.

```js
const cap = await fetch("/api/v1/auth/captcha").then(r => r.json());
const created = await fetch("/api/v1/entries", {
  method: "POST", credentials: "same-origin",
  headers: { "Content-Type": "application/json", "X-SpaceTen-Request": "1" },
  body: JSON.stringify({
    kind: "bulletin", title: "заголовок", body: "текст",
    visibility: "public", allow_comments: true, lifespan: 10,
    media: [], captcha_id: cap.id, captcha: "<текст с картинки>",
  }),
}).then(r => r.json());
```

## PATCH /entries/{id}

Изменить свою публикацию. **[из кода]** Кто может: автор, до `editable_until` — запись блога и бюллетень можно править только **30 минут** после публикации (у форума/layouts окна нет).

Тело — те же поля, что у создания, без `kind` и без капчи. У блога и бюллетеня `media` отправляется только если набор картинок изменился (полный новый список id); без поля остаются старые. У layout сайт шлёт только `{title, body, visibility, allow_comments}`.

## DELETE /entries/{id}

**[из кода]** Кто может:

- автор — без тела;
- модератор/админ — с телом `{ "reason": string }` (до 2000; текст «Removal reason shown to the author» показывается автору).

После удаления сайт перечитывает ленты и уходит на список раздела.

---

## Оформление текста

**[из кода 16.12]** Появилось 16.12. Сайт сам рисует знаки оформления в **записях блога и бюллетенях** (и в начале текста в лентах). В темах форума, комментариях, чате и профиле они остаются обычными символами. Отдельного поля нет: всё лежит в `body`, и программа, которая показывает публикации сама, должна разобрать их у себя.

| Пишут | Получается |
|---|---|
| `**текст**` | жирный |
| `*текст*` | курсив |
| `__текст__` | подчёркнутый (не внутри слова) |
| `~~текст~~` | зачёркнутый |
| `***текст***` | жирный курсив |
| `\|\|текст\|\|` | спойлер: закрыт, пока не нажмут |
| `` `код` `` | код в строке |
| `[подпись](https://…)` | ссылка, только `http`/`https`; в подписи можно оформление, но не другую ссылку |
| три обратных апострофа на отдельной строке, после них можно имя языка, и такие же в конце | блок кода |
| строки, начинающиеся с `>` | цитата |
| первая строка с `**>`, последняя кончается на `\|\|` | сворачиваемая цитата («Show quote») |

- Одиночное `_` ничего не значит. Обратная черта перед `*`, `_`, `~`, `|`, `>`, `[`, `]` и обратным апострофом отменяет знак: `\*`.
- Открывающий знак должен стоять вплотную к тексту, закрывающий — сразу после него. Знак без пары показывается как есть. Исключение — лента: там незакрытый `||` прячет всё до конца, чтобы обрезанный `preview` не раскрыл спойлер.
- В ленте ссылки не нажимаются: остаётся подпись, без адреса.
- Если в записи **блога** есть HTML-теги (вне кода), она рисуется как HTML по правилам [site-limits.md](site-limits.md), а оформление работает внутри текста между тегами. Без тегов — просто текст с оформлением. В бюллетене теги видны как текст.

---

## GET /categories/{kind}

Разделы. **[живой ответ 15.12]** `kind` = `blog`, `bulletin` или `forum`; другое → `404 "Area not found."`.

| Параметр | |
|---|---|
| `include_archived=true` | вместе с архивными (сайт ставит на страницах раздела) |

```json
[{ "id": "<category_id>", "slug": "general", "name": "General", "description": "", "group_name": "SpaceTen", "archived": false, "topics_count": 313 }]
```

`group_name` — группа, под которой раздел стоит в списке (пустая → «SpaceTen»). В архивный раздел писать нельзя (кнопки создания нет), старое читается.

Страницы `/blog/category/:filter`, `/forum/category/:filter`, `/bulletins/category/:filter` ищут раздел по `id`, `slug` или `name` (без учёта регистра).

---

## Подписка на блог

### GET /people/{id}/blog-subscription

**[живой ответ]** Работает и без входа (`subscribed: false`). `{id}` — только UUID, с ником `422`.

```json
{ "subscribers": 0, "subscribed": false }
```

### PUT /people/{id}/blog-subscription — подписаться

### DELETE /people/{id}/blog-subscription — отписаться

**[из кода]** Без тела. Себя сайт подписать не даёт (кнопки нет). Подписчик получает уведомление `blog.subscribed` у автора (см. [notifications.md](notifications.md)), а записи блога попадают в `GET /entries?kind=blog&subscribed_only=true`.

---

## Форум: ответы

Ответ в теме — это комментарий публикации: `POST /entries/{topic_id}/comments` с `{ body, media, captcha_id, captcha }` (страница `/forum/reply/:id`); с 14.12 капча обязательна, с ней форум принимает и картинки. Если тема `closed:true`, сайт пишет «This topic is closed.» и формы не показывает. Подробно — [comments-reactions-marks.md](comments-reactions-marks.md).

## Закрепление публикаций

Закрепляют только модераторы. В лентах это видно по `pinned_until`.
