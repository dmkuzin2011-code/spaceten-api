# Сайт как приложение: маршруты, режим `embed=app`, DOM

Для программ, которые открывают сайт внутри себя (WebView, CDP) и встраиваются в страницу. Всё **[из кода]** `index-*.js` и чанков, если не сказано иное.

Сайт — React SPA с клиентской маршрутизацией (react-router). Любой адрес отдаёт один и тот же `index.html`; содержимое решает JS. Переход внутри сайта не перезагружает страницу — следить за адресом можно через `navigation.currententrychange` / `popstate` (так делает spaceten web desktop **[из наших программ]**).

---

## Маршруты

| Путь | Что |
|---|---|
| `/` | лендинг (вошедшего перекидывает на `/home`) |
| `/home` | главная вошедшего |
| `/login`, `/signup`, `/reset-password`, `/qr-login` | вход, регистрация, сброс, QR-вход (`/qr-login#<token>`) |
| `/logout` | редирект на `/home` (сам выход — `POST /auth/logout`) |
| `/leave?to=<url>` | предупреждение перед уходом на внешний сайт |
| `/browse?view=all\|new\|online&page=` | люди |
| `/search/:query?` (или `/search?q=`) | поиск людей |
| `/profile` | свой профиль; `/profile/:id` — профиль по нику или id; `/profile/:id/comments` — все комментарии |
| `/friends/:id?`, `/friends/:id/search/:query` | друзья |
| `/requests` | заявки в друзья; `/requests/add/:id?` — подтвердить заявку |
| `/favs` | избранные люди и layouts; `/favs/add?id=…[&type=layout]` |
| `/blocks`, `/block_user?id=` | блокировки |
| `/relationships`, `/relationships/request/:id` | роли отношений |
| `/activity?category=activity\|friends\|relationships` | уведомления |
| `/settings` (`#settings-account`, `#settings-security`, `#settings-privacy`, `#settings-sessions`, `#settings-qr`, `#settings-more`; принимаются и короткие `#qr` и т. п.), `/settings/notifications` | настройки |
| `/edit_profile[?layout=<id>]`, `/edit_status`, `/edit_photo`, `/edit_links` | редактирование профиля |
| `/blog`, `/blog?view=top\|subscriptions`, `/blog/category/:c`, `/blog/user/:u`, `/blog/:id`, `/blog/:id/comments` | блоги |
| `/create_blog`, `/edit_blog/:id`, `/manage_blog` | свои записи |
| `/bulletins[?view=top\|friends]`, `/bulletins/category/:c` (с 15.12), `/bulletins/user/:u`, `/user_bulletins`, `/bulletin/:id`, `/bulletin/:id/comments`, `/create_bulletin`, `/edit_bulletin/:id` | бюллетени |
| `/forum`, `/forum/recent`, `/forum/top`, `/forum/my_topics`, `/forum/category/:c`, `/forum?author=`, `/forum/topic/:id`, `/forum/topic/:id/comments`, `/forum/reply/:id`, `/forum/new_topic`, `/forum/edit_topic/:id` | форум |
| `/layouts`, `/layouts/popular\|recent\|mine\|favorites`, `/layouts/tag/:tag`, `/layouts/share`, `/layouts/:id`, `/layouts/:id/comments` | layouts |
| `/messenger`, `/messenger/new[?view=]`, `/messenger/:id`, `/messenger?user=<id или ник>` | чат (`/messages`, `/messages/create` — старые адреса, редирект) |
| `/add_comment/:type/:id[?reply_to=]` | редирект на `…/comments#profile-comment-editor` (`type`: profile, blog, bulletin) |
| `/report/:type/:id`, `/report_abuse[?type=]` | жалобы |
| `/invite` | пригласить (кнопки «поделиться»); запросов к API нет |
| `/banned` | старый адрес: вошедшего ведёт на `/home`, остальных — на `/login` |
| `/donate` | редирект на `/support#donations` |
| `/about`, `/help` (`#themes` — гид по темам), `/rules`, `/tos`, `/privacy`, `/csae`, `/support` | статические страницы |
| всё прочее | страница 404 |

Публичные файлы: `/downloads/latest.json` и `/downloads/spaceten-android.apk` (Android-приложение), `/public/sounds/nav.wav`, `post.wav`, `msg-send.wav`, `msg-receive.wav`, `/public/icons/…`, `/fonts/*.woff2`.

---

## Режим встраивания `?embed=app`

Сайт умеет работать «внутри приложения» (это режим для Android-клиента, но им можно пользоваться и в своей программе).

Включается, если к адресу добавлено `?embed=app` и путь один из:

- `/edit_profile`, `/edit_photo`, `/edit_status`, `/edit_links` (здесь же запросы получают заголовок `X-SpaceTen-Profile-Editor: 1`);
- `/profile/<ник>`, `/profile/<ник>/comments`, `/blog/<id>`, `/blog/<id>/comments`, `/bulletin/<id>`, `/bulletin/<id>/comments`, `/forum/topic/<id>`, `/layouts/<id>`, `/layouts/<id>/comments`.

Что меняется:

- нет шапки, меню и подвала — вся страница в `<div class="container st-app-embed" data-app-theme="light|dark">`;
- `&app_theme=dark` — тёмное оформление интерфейса (не профиля);
- клики по ссылкам перехватываются (приложение само решает, куда идти);
- на страницах профиля проставляются атрибуты готовности (см. ниже);
- `&native_profile_identity=1` — имя/фото рисует приложение, сайт их не дублирует;
- `&app_comment_edit=1` — редактирование комментария открывается отдельной страницей.

### Живой предпросмотр темы (`app_style_preview=1`)

`/profile/<свой ник>?embed=app&app_style_preview=1[&app_theme=dark]` показывает **свой** профиль в рамке телефона с **черновым** `html_css_code`, не сохраняя его:

1. Хост (нативный WebView — сайт принимает сообщение только с `event.source === null`, т. е. не из другого окна/iframe) отправляет в окно сообщение-строку `"spaceten-style-preview"` с `MessagePort`.
2. Страница отвечает в порт `"connected"` и ставит на `main` атрибут `data-app-style-bridge`.
3. Хост шлёт в порт JSON-строку `{"style": "<черновой html_css_code>", "scroll": <px>}` (`style` до 50 000 символов).
4. Когда профиль отрисован (есть `[data-app-profile-ready]`, `.st-profile-columns`, и нет `[data-app-profile-comments-pending]`), страница прокручивает на `scroll` и шлёт `"ready"`; при ошибке — `"error"`.

Размер телефона 800×1672 px, масштаб — CSS-переменная `--phone-scale`.

---

## Атрибуты готовности и состояния

| Атрибут | Где | Значение |
|---|---|---|
| `data-app-profile-ready` | страница профиля | профиль загружен (или ошибка загрузки) |
| `data-app-profile-comments-pending` | | комментарии ещё грузятся |
| `data-app-profile-empty` | блоки и строки интересов/блёрбов | секция пустая (нет текста, картинки, iframe, `hr`) |
| `data-app-profile-compact` | `.st-profile-columns` | компактный вид |
| `data-app-style-error` | | «Could not load your profile.» |
| `data-app-theme` | `.st-app-embed`, `.app-style-preview` | `light` / `dark` |
| `data-image-drop` | зоны загрузки картинок | `active` / `idle` |
| `data-profile-layout-root` | `<html>` внутри shadow DOM профиля | корень для `:root` в CSS профиля |
| `.st-field-limit[data-count][data-exceeded]` | под полями ввода | «N / M characters · K / L lines», `data-exceeded="true"` — превышен лимит |

---

## Полезные DOM-классы

### Общие

| Класс | Что |
|---|---|
| `#root` | корень React (пустой `#root` = страница упала; web desktop в этом случае перезагружает страницу **[из наших программ]**) |
| `.container` | обёртка страницы; `.st-app-embed` — в режиме приложения |
| `.site-header`, `.site-navigation`, `.logo`, `.search-area`, `.search-aero-form`, `.search-aero-field`, `.user-menu-list`, `.mobile-nav-toggle` | шапка |
| `.notification-badge` | счётчик в меню |
| `.main-content`, `.left-col`, `.right-col`, `.st-page`, `.st-panel`, `.section`, `.section-header` (+ `.heading-blue`, `.heading-orange`, `.heading-blue-dark`) | раскладка |
| `.st-error` (`role="alert"`) | ошибка; `.st-classic-button`, `.link-button`, `.btn-save`, `.st-actions` | кнопки |
| `.st-avatar`, `.st-avatar-placeholder` | аватары |
| `dialog` + `.st-confirm-actions` | окно подтверждения (сайт использует нативный `<dialog>` и `showModal()`) |

### Профиль

| Класс | Что |
|---|---|
| `.st-layout-boundary` | хост shadow DOM в layout-режиме (`element.shadowRoot`, режим `open`) |
| `main.st-profile-page.st-profile-theme` (`.st-theme-active.st-custom-theme`, если есть тема) | страница профиля |
| `.profile.st-profile-columns.st-compatible-profile` | две колонки |
| `.profile-left-col` (`.col.w-40.left`), `.profile-right-col` | колонки |
| `.st-profile-name`, `.general-about`, `.profile-pic`, `.profile-info`, `.mood`, `.st-profile-url` | шапка профиля |
| `.contact-box`, `.contact-item`, `.contact-aero-icon` | кнопки действий |
| `.table-section`, `.details-table`, `.interests-section`, `.interests-table`, `.label-col`, `.data-col` | интересы и ссылки |
| `.blurbs`, `.blurb-header`, `.blurb-content` | About me / Who I'd like to meet |
| `.friends`, `.friends-grid`, `.friend-node`, `.st-friend-count` | друзья |
| `#profile-comments`, `.st-profile-comments`, `.comments-table`, `#profile-comment-editor` | комментарии |
| `.profile-player`, `.profile-player-background` | плееры iframe (фоновый — 1×1) |
| `.st-profile-blink` | бывший `<blink>` |
| `.awards`, `.award`, `.first-100-profile-badge` | значки |

### Редактор профиля

`.st-profile-editor`, `.st-profile-edit-fields`, `textarea[name=html_css_code]`, `[name=about]`, `[name=meet]`, `[name=interests_*]`, `.st-theme-images` (картинки темы), `.legacy-status` (`/edit_status`: поля `status`, `mood`, `intro`), `.legacy-links` (`/edit_links`), `.legacy-photo-editor` (`/edit_photo`). При программной вставке значения сайт ждёт событие `input` с `bubbles:true` (так он сам обновляет поле при «Use this layout»).

### Записи блога, бюллетени, реклама

С 16.12 **[из кода]**: `.publication-code` (блок кода), `.publication-quote`, `.publication-quote-details` (сворачиваемая), `.publication-spoiler-frame` с кнопкой `.publication-spoiler` (закрыт) или `.publication-spoiler-revealed` (открыт; текста закрытого спойлера в DOM нет). Текст записи — `.blog-body`, начало в ленте — `.blog-entry-text`.

Блок рекламы в лентах — `aside.st-ad-feed` (внутри `.st-ad-frame`, `.st-ad-creative[data-state=active|staged|outgoing]`, `.st-ad-link`), запросы — в [ads.md](ads.md).

### Мессенджер

`.legacy-messenger.messenger-wrapper`, `.chat-item` (`.active`, `.pinned-chat`), `.unread-badge`, `.st-legacy-chat`, `.chat-header`, `.msgs-area`, `.message-wrap`, `#msg-<message_id>`, `.bubble`, `.bubble-text`, `.msg-time`, `.msg-status` («Read»/«Sent»), `.msg-reactions`, `.reaction-pill`, `.chat-pin-bar`, `.connection-status`, `.chat-send-restricted`, `.reply-compose`, `.attach-btn`, `.send-btn`.

С 16.12 на странице беседы любая печатная клавиша без Ctrl/Alt/Cmd (кроме пробела) ставит курсор в поле сообщения, если фокус не в другом поле и не открыт `<dialog>` **[из кода]**. Своим горячим клавишам из одной буквы нужен `preventDefault()` раньше, чем событие дойдёт до `document`.

### Уведомления

`.notification-page`, `.notification-categories`, `.notification-list`, `.notification-unread`, `.notification-service-message`.

---

## События, хранилище, каналы

| Что | |
|---|---|
| `window` событие `spaceten:comment-posted` | после отправки комментария (картинки с ошибкой перезагружаются) |
| `BroadcastChannel("spaceten-auth")`, сообщение `"credentials-changed"` | вкладки сообщают друг другу о смене аккаунта |
| `localStorage["spaceten_email"]` | запомненный e-mail входа |
| `sessionStorage["spaceten-ad-visit"]` | случайный UUID вкладки для учёта показов рекламы (с 16.12) |
| звуки | `/public/sounds/nav.wav` (переходы), `post.wav` (публикация), `msg-send.wav`, `msg-receive.wav` (чат) |
| WebSocket сводки | сайт сам открывает `/api/v1/chat/ws?summary=true`; встроиться можно, подменив `window.WebSocket` до загрузки сайта и слушая его пакеты (так делает web desktop, без лишнего соединения **[из наших программ]**) |

---

## Советы по встраиванию

- Читать данные лучше через API (`fetch('/api/v1/…')` из страницы), а не из DOM: классы меняются при обновлениях сайта.
- В layout-режиме разметка профиля — в `document.querySelector('.st-layout-boundary').shadowRoot`; `document.querySelector` внутрь не заглядывает.
- После правки профиля через API (`PATCH /me/profile`) уже открытая страница сама не перечитает данные — проще перейти на страницу заново.
- Ответы на действия сайт показывает в окне `<dialog>`; автоматизация кликов должна их подтверждать.
