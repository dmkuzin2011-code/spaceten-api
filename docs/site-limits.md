# Что сайт пропускает в HTML/CSS профиля

Источник — клиентский «очиститель» в `profile-theme-*.js` и обёртка `profile-layout-surface-*.js` **[из кода]**, плюс то, что мы уже знали по своему редактору тем (spaceten studio) **[из наших программ]**. Сервер хранит поля как есть (`GET /people/{id}` возвращает исходный `html_css_code`) — **всё вырезание происходит в браузере при отрисовке**. Значит, правила ниже определяют, что увидит посетитель, а не что сохранится.

Те же правила применяются к `about`, `meet`, полям интересов, коду layouts и CSS темы записи блога. У текста записей блога и бюллетеней с 16.12 есть ещё своё оформление знаками (`**`, `||`, `>`…) — см. [entries-blog-bulletins-forum.md](entries-blog-bulletins-forum.md#оформление-текста).

---

## Лимиты полей

Проверяются на клиенте до отправки (символы / строки) **[из кода]**:

| Поле | Символов | Строк |
|---|---|---|
| `html_css_code` профиля | 24 000 | 800 |
| `about`, `meet` | 6 000 | 200 |
| каждое `interests_*` | 3 000 | 120 |
| `status` / `mood` / `intro` | 280 / 60 / 120 | — |
| код layout (`body`) | 24 000 | 800 |
| заголовок layout | 160 | — |
| заголовок публикации | 150 | — |
| текст записи блога | 24 000 | 800 |
| `theme_css` записи блога | 16 000 | 600 |
| текст бюллетеня / темы форума | 10 000 | 400 |
| комментарий | 10 000 | 400 |
| сообщение в чате | 8 000 | 400 |
| поиск внутри беседы / поиск людей | 120 / 80 | — |
| картинок в записи блога, бюллетене, комментарии, сообщении | 4 | — |
| причина удаления, ответ модератора | 2 000 | — |
| пароль (форма настроек) | 12…128 | — |
| своя роль в «отношениях» | 35 | — |

Строки считаются как `число переводов строк + 1` (`\r\n`, `\r`, `\n`). Символы — это `String.length` в JS, то есть **единицы UTF-16**: эмодзи считается за два. Числа сверены с кодом 15.12.

Пределы отрисовки:

- одно поле HTML длиннее **50 000** символов или **1 200** строк не рисуется вовсе («This content exceeds the display limit»);
- весь CSS профиля (код + все `<style>` из блоков) — первые **72 000** символов, не больше 40 таблиц стилей;
- не больше **700** правил CSS, **1 200** HTML-узлов, вложенность HTML до **24**;
- не больше **32** картинок `<img>` и **3** `<iframe>` на поле.

---

## Два режима отрисовки

| Режим | Когда | Как |
|---|---|---|
| **layout** (Shadow DOM) | `html_css_code` не пуст, **или** в `about` / `meet` / интересах есть `<style`, `<iframe`, `style=`, `id=`, `class=` | вся страница профиля рисуется внутри `<div class="st-layout-boundary">` с открытым shadow root, в котором свои `<html data-profile-layout-root><body>`; стили сайта лежат там же в `@layer spaceten-responsive, spaceten-layout-base` |
| **классический** | иначе | CSS оборачивается в `@scope (.st-profile-theme) { … }`, фон страницы — отдельно на `body` |

Для темы своей программы почти всегда важен **layout**-режим: он включается, как только `html_css_code` не пуст.

### Что следует из слоёв (layout-режим)

- Стили профиля идут **вне слоёв** → обычные объявления пользователя всегда сильнее стилей сайта, независимо от специфичности.
- Но `!important` в слоях сайта сильнее `!important` пользователя. В слое `spaceten-responsive` сайт форсирует, например, `width:100%!important; max-width:100%!important; min-width:0!important` для `.st-profile-page .profile`, `.profile>.col`, а внутри блоков (`.blurbs .section`, `.data-col`) — `min-width:0; max-width:100%; overflow-wrap:anywhere` и `img{height:auto}` (всё `!important`). Это не перебить.
- `:root` в CSS профиля автоматически превращается в `[data-profile-layout-root]` (корень внутри shadow DOM).
- Селекторы с `:host`, `:host-context`, `::slotted`, `::part` — **правило выбрасывается целиком**.

---

## CSS: что выбрасывается

Где берётся CSS: если в поле **нет ни одного тега** — всё поле считается CSS; иначе берётся только содержимое `<style>…</style>`. HTML-комментарии в начале (`<!-- … -->`) срезаются.

| Что | Что происходит |
|---|---|
| `@import` | **выбрасывается** (в классическом режиме вырезается регуляркой, в layout-режиме не поддерживается `CSSStyleSheet.replaceSync`). Шрифты подключать только через `@font-face` **[из наших программ: так и делаем]** |
| `@font-face` | разрешён: до 32 штук, имя семейства — буквы/цифры/`_`/пробел/`-`, до 80 символов. Сайт **переименовывает** семейство в `st-profile-font-<id>-N` и сам подменяет имя в `font`, `font-family` и в пользовательских свойствах `--*`. Правило без `src` выбрасывается. Шрифты вставляются в `<head>` документа |
| `@keyframes` | разрешены, имя `[a-z_][\w-]*` (до 81 символа), до 100 шагов (в классическом режиме — 16 анимаций по 30 шагов, имена переименовываются) |
| `@media`, `@supports`, `@container`, `@layer` | разрешены (заголовок до 600 символов); в классическом режиме — только `@media`, `@supports`, `@container`, условие до 320 символов |
| вложенный CSS (nesting) | поддерживается в layout-режиме, глубина до 8 |
| селектор длиннее 1 200 символов или с `\` | правило выбрасывается |
| свойства `behavior`, `-moz-binding` | выбрасываются |
| значение с `\`, `{`, `}`, `<`, `>` (вне кавычек) или длиннее 8 192 | объявление выбрасывается |
| `expression(`, `javascript:` | объявление выбрасывается (классический режим) |
| `url(…)` с неразрешённым адресом | **объявление выбрасывается целиком** |
| `image(`, `src(`, `image-set(` с кавычками | объявление выбрасывается |
| анимация со значением через `var()` | выбрасывается (классический режим); `animation-name` должен ссылаться на `@keyframes` из того же профиля |

### Разрешённые адреса в `url()`

1. `https://…` — без порта, без логина/пароля, без `#фрагмента`, до 2 048 символов, без пробелов и `\`. Протокол `//host/…` считается `https:`.
2. `/api/v1/media/<uuid>` — картинки сайта (в том числе «Theme images» профиля); можно и полным адресом того же сайта.
3. `data:image/(avif|gif|jpeg|png|webp|svg+xml)…` — встроенные картинки.
4. только в `src` у `@font-face`: `/fonts/<имя>.woff` или `.woff2` (шрифты самого сайта).

Отсюда известные ограничения: **картинки только https и без порта**; `http://`, `ftp:`, адреса с `:8080` — пропадают вместе со всем объявлением.

### Shorthand с `var()`

**[из наших программ]**, объяснение **[из кода]**: очиститель разбирает CSS через браузерный `CSSStyleSheet` и потом заново сериализует объявления. Свойство-сокращение (`background`, `border`, `font`, `margin`…), значение которого содержит `var()`, браузер хранит как «отложенную подстановку». Если **после** него идёт длинная форма того же семейства (`background: var(--bg); background-size: cover;`), браузер при сериализации раскладывает сокращение на длинные формы с пустыми значениями — и сокращение теряется. В классическом режиме теряется **любое** сокращение с `var()`. Как обойти: писать длинные формы (`background-color: var(--bg)`), либо ставить сокращение последним.

---

## HTML: что остаётся

### Разрешённые теги

`a abbr address article aside b bdi bdo blink blockquote br caption center cite code col colgroup data dd del details dfn div dl dt em fieldset figcaption figure font footer h1 h2 h3 h4 h5 h6 header hgroup hr i img ins kbd label legend li main map marquee mark menu meter nav ol optgroup option output p picture pre progress q rp rt ruby s samp section small source span strike strong sub summary sup table tbody td tfoot th thead time tr u ul var wbr`

### Вырезаются вместе с содержимым

`base embed form input link math meta object script select style svg template textarea video audio` (а `iframe` — по отдельным правилам ниже). То есть **JS, формы, `input`, `svg`, `video`/`audio` не работают** **[из наших программ: подтверждено]**. `<style>` из разметки удаляется, но его содержимое уже забрано в CSS профиля.

### Неизвестные теги

Любой другой тег (например, `<custom-el>`, `<button>`) заменяется на `<span>` с теми же детьми.

### Атрибуты

Остаются только:

- `class` — до 30 классов; имя: в layout-режиме буквы (включая кириллицу), цифры, `_`, `-` (до 81 символа); в классическом — `[a-z][a-z0-9_-]*`;
- `id` — по тем же правилам;
- `style` — проходит через тот же фильтр CSS (см. выше);
- `title`, `lang`, `dir`, `role` — до 240 символов;
- `aria-*`, `data-*` — до 500 символов;
- особые атрибуты отдельных тегов (ниже).

Все обработчики (`onclick` и т. п.), `href` не у `<a>`, `src` не у `img`/`source`/`iframe` — выбрасываются.

### Особые теги

| Тег | Что остаётся |
|---|---|
| `<a>` | `href` только `http(s)` (относительные разрешаются от сайта); внешние ссылки ведут через `/leave?to=…` (страница-предупреждение); всегда `target="_blank" rel="noopener noreferrer nofollow ugc"`. В layout-режиме `href="#id"` остаётся якорем внутри профиля |
| `<img>` | `src` — по правилам `url()` (https без порта или `/api/v1/media/<uuid>`), `alt`, `width`/`height` (до 4 цифр). Всегда `loading="lazy" referrerpolicy="no-referrer"`. Без допустимого `src` тег удаляется |
| `<picture><source>` | `type` (image/png, jpeg, gif, webp, avif), `media` (до 180 символов), `srcset` (адреса по тем же правилам); без `srcset` — удаляется |
| `<td>`, `<th>` | `colspan`, `rowspan` (до 2 цифр), `scope` у `th` |
| `<details>` | `open` |
| `<marquee>` | `direction` (left/right/up/down), `behavior` (scroll/slide/alternate), `loop`, `scrollamount`, `scrolldelay` (до 4 цифр) |
| `<font>` | `color`, `size` 1…7 (переводится в `font-size`), `face` |
| `<blink>` | превращается в `<span class="st-profile-blink">` |

Элементы с `position: fixed` (в атрибуте `style` или по правилам CSS профиля) сайт выносит в `document.body` — чтобы «фиксированное» было фиксированным относительно окна, а не shadow DOM.

### `<iframe>` — только плееры

Не больше 3. Адрес из `src` переписывается в «официальный» плеер; всё остальное удаляется. Разрешённые источники (совпадает с `frame-src` в CSP сайта **[живой ответ]**):

| Сервис | Что принимается | Во что превращается |
|---|---|---|
| YouTube | `youtube.com/watch?v=`, `youtu.be/`, `/embed/`, `/shorts/`, `/live/`, плейлисты `list=` | `https://www.youtube-nocookie.com/embed/<id>?playsinline=1&controls=…` (+ `autoplay`, `loop`, `mute`, `start`, `end`) |
| Spotify | `open.spotify.com/(track\|album\|playlist\|artist\|show\|episode)/<id>` | `open.spotify.com/embed/…` |
| SoundCloud | страница трека/плейлиста или `w.soundcloud.com/player/?url=` | `w.soundcloud.com/player/?url=…&auto_play=` |
| Mixcloud | `mixcloud.com/<user>/<mix>/` | `www.mixcloud.com/widget/iframe/?feed=…` |
| Bandcamp | `bandcamp.com/EmbeddedPlayer/album=…` | как есть |
| Apple Music | `music.apple.com/<cc>/(album\|playlist\|song)/…` | `embed.music.apple.com/…` |
| Vimeo | `vimeo.com/<id>`, `player.vimeo.com/video/<id>` | `player.vimeo.com/video/<id>` |
| Twitch | канал, `/videos/<id>`, клипы | `player.twitch.tv/?channel=…&parent=<хост сайта>` / `clips.twitch.tv/embed` |
| Deezer | track/album/playlist/episode | `widget.deezer.com/widget/dark/…` |
| hearthis.at, Giphy, iHeart, Dailymotion (`/player/<id>.html`) | | официальные встраивания |

- `height` из атрибута — 1…1080, иначе высота по умолчанию для сервиса; `width` — 1…1920 или 1…100 %.
- **Фоновая музыка YouTube**: если у `iframe` `width="0" height="0"`, или он скрыт CSS (`display:none`, либо `visibility:hidden` при нулевой ширине), или (в теме профиля) у него `autoplay=1` — сайт делает плеер 1×1 px и выносит в `body`, чтобы звук играл.
- Песочница плеера: `sandbox="allow-scripts allow-same-origin"`, `allow="autoplay; encrypted-media; fullscreen; picture-in-picture"`.
- **[из наших программ]** Официальные клипы на YouTube в плеере не играют (сайт открыт по голому IP, YouTube такие встраивания часто запрещает), а треки каналов «… - Topic» играют.

---

## CSP сайта

**[живой ответ]** заголовок на ответах API (у страниц, скорее всего, такой же):

```
default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline' https:; font-src 'self' https:;
img-src 'self' data: blob: https:; media-src 'self' blob:; connect-src 'self'; object-src 'none';
frame-src https://www.youtube-nocookie.com https://open.spotify.com https://w.soundcloud.com https://bandcamp.com
  https://www.mixcloud.com https://embed.music.apple.com https://player.vimeo.com https://player.twitch.tv
  https://clips.twitch.tv https://widget.deezer.com https://hearthis.at https://giphy.com https://www.iheart.com
  https://geo.dailymotion.com;
frame-ancestors 'none'; base-uri 'none'; form-action 'self'
```

Следствия: шрифты и стили — только с https; картинки — https или data:; звук/видео со сторонних сайтов напрямую нельзя (только через плееры из `frame-src`); сайт нельзя встроить в чужой `iframe` (`frame-ancestors 'none'`, `X-Frame-Options: DENY`).
