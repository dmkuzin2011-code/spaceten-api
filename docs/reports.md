# Жалобы и обращения в поддержку

Всё **[из кода]** — на живой сайт жалобы не отправлялись.

Страницы: `/report/:type/:id` (кнопки «Report» у профиля, комментария, публикации, layout), `/report_abuse` (общая форма), `/report_abuse?type=<category>` (с выбранной категорией), `/support`.

`type` в адресе страницы: `profile`, `user`, `avatar`, `comment`, `blog`, `bulletin`, `forum`, `layout`. Подписи типов целей у сайта: profile — Profile, avatar — Profile photo, blog — Blog post, bulletin — Bulletin, comment — Comment, forum — Forum topic, layout — Layout, link — Linked page.

---

## POST /reports

Создать жалобу или обращение. Кто может: кто угодно; **без входа нужна капча** (`GET /auth/captcha`).

| Поле | Тип | |
|---|---|---|
| `category` | string | `rules` (правила сообщества), `illegal` (незаконное), `copyright`, `child_safety`, `privacy` (личные данные), `appeal` (обжаловать решение), `support` (помощь с аккаунтом/сайтом) |
| `account_id` | string | цель — человек (для `type` = profile / user / avatar) |
| `comment_id` | string | цель — комментарий |
| `entry_id` | string | цель — публикация (blog / bulletin / forum / layout) |
| `profile_target` | `"profile"` \| `"avatar"` \| null | что именно в профиле: весь профиль или фото (только вместе с `account_id`) |
| `reason` | string | описание |
| `content_url` | string \| null | ссылка на содержимое (если цели-id нет) |
| `contact_email` | string \| null | |
| `full_name` | string \| null | для `illegal` и `copyright` |
| `country` | string \| null | для `illegal` и `copyright` |
| `good_faith` | bool | подтверждение добросовестности |
| `related_case` | string \| null | код связанного дела (для обжалования) |
| `captcha_id`, `captcha` | string | только без входа |

Отправляется ровно одно из `account_id` / `comment_id` / `entry_id` (или ни одного — тогда `content_url`).

Ответ: объект дела, сайт показывает `case_code` (код, по которому можно проверить статус).

```js
await fetch("/api/v1/reports", {
  method: "POST", credentials: "same-origin",
  headers: { "Content-Type": "application/json", "X-SpaceTen-Request": "1" },
  body: JSON.stringify({
    entry_id: "<entry_id>", category: "rules", reason: "спам",
    profile_target: null, content_url: null, contact_email: null,
    full_name: null, country: null, good_faith: true, related_case: null,
  }),
}).then(r => r.json());   // -> { case_code: "…", … }
```

## POST /reports/status

Проверить дело по коду. Тело: `{ "case_code": string }` (до 36 символов — это UUID). Вход и капча не нужны.

Ответ (поля, которые показывает сайт): `status` — `open` («Awaiting review»), `resolved` («Closed after review»), `dismissed` («Closed without action»); `decided_at`; `decision_note` (ответ модератора).

Адрес страницы с конкретным делом: `/report_abuse#case-<uuid>`.

