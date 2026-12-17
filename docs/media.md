# Картинки (media)

Все картинки на сайте — объекты `/media/{id}` с UUID. Загрузка идёт в два шага: отправить файл, дождаться обработки. Потом id вставляют в нужное поле (`avatar_id`, `media[]` публикации/комментария/сообщения, картинки темы профиля, иконка API-приложения).

---

## POST /media

Загрузить файл. **[из кода]** Кто может: вошедший.

- Тело — `multipart/form-data` с одним полем **`file`**. `Content-Type` вручную не ставить (браузер подставит boundary), но `X-SpaceTen-Request: 1` нужен.
- Ограничения на клиенте: JPEG, PNG, WebP, GIF (по MIME или расширению `.jpg .jpeg .png .webp .gif`), размер от 1 байта до **10 MiB**. Иконка API-приложения: png/jpeg/gif/webp.
- Ответ: `{ "id": string, ... }` — id сразу известен, но картинка ещё обрабатывается.
- Сервер всё перекодирует в **неподвижный WebP**: от GIF и от анимированного WebP остаётся один кадр (проверено 14.12: 6 кадров → 1) **[из наших программ]**. Анимации на сайте нет ни через какой формат.
- Пока картинка ни к чему не прикреплена, её видит только загрузивший **[из наших программ]**.
- Один `id` можно прикреплять много раз — например, к нескольким сообщениям чата **[из наших программ]**.

## GET /media/{id}/status

Статус обработки. **[живой ответ 17.12]** для своей картинки; для чужой: `404 {"detail":"Image not found."}` — статус видит только владелец. Без входа — `401` **[живой ответ 15.12]**.

Ответ: `{ "id": string, "state": "pending" | "ready" | "rejected", "width": int, "height": int }` (размеры видели у готовой картинки; значения `state`, кроме `ready`, — **[из кода]**) — поле называется именно `state`. Пока не `ready`/`rejected` — ждать (незнакомое значение считать за «ждать»).

Сайт опрашивает так: до 35 раз, первые 10 — через 450 мс, дальше через 950 мс (итого около 30 с). `rejected` — «The image could not be processed.»; не дождались — «Image processing is still pending».

```js
async function uploadImage(file) {
  const fd = new FormData();
  fd.set("file", file);
  const up = await fetch("/api/v1/media", {
    method: "POST", credentials: "same-origin",
    headers: { "X-SpaceTen-Request": "1" }, body: fd,
  }).then(r => r.json());
  for (let i = 0; i < 35; i++) {
    await new Promise(r => setTimeout(r, i < 10 ? 450 : 950));
    const s = await fetch(`/api/v1/media/${up.id}/status`, { credentials: "same-origin" }).then(r => r.json());
    if (s.state === "ready") return s.id;
    if (s.state === "rejected") throw new Error("rejected");
  }
  throw new Error("still pending");
}

// аватар
const id = await uploadImage(file);
await fetch("/api/v1/me/profile", {
  method: "PATCH", credentials: "same-origin",
  headers: { "Content-Type": "application/json", "X-SpaceTen-Request": "1" },
  body: JSON.stringify({ avatar_id: id }),
});
```

Сколько картинок куда можно прикрепить:

| Куда | Максимум |
|---|---|
| аватар (`avatar_id`) | 1 |
| запись блога (`media`) — с 15.12 в форме сайта | 4 |
| бюллетень (`media`) | 4 |
| комментарий (`media`) | 4 |
| сообщение в чате (`media`) | 4 |
| layout (скриншоты) | без явного лимита на клиенте |
| картинки темы профиля (`theme_media`) | 12 |

## GET /media/{id}

Сама картинка. **[живой ответ]** **[из наших программ]**

- Ответ — бинарный, например `Content-Type: image/webp` (сервер перекодирует загруженное), `Cache-Control: private, max-age=60, must-revalidate`, `ETag: "<media_id>"`, `Vary: Cookie, Authorization` **[живой ответ 15.12]** (`Cache-Control` перепроверен 16.12).
- **Уменьшенных вариантов на 17.12 нет, картинка всегда приходит целиком.** Незнакомые параметры (`?w=96`, `?size=small`, `?thumbnail=true`) молча игнорируются: `200` и тот же полный файл. `/media/{id}/thumb` → `404`. **[живой ответ 17.12]** Аватары — тоже WebP в полном размере, встречались до 1220×1220 и 157 КБ **[живой ответ 16.12]**, хотя в списках сайт рисует их по 80–100 px. Своей программе, которая показывает много лиц, стоит уменьшать и хранить их у себя.
- `max-age=60, must-revalidate`: минуту картинку можно брать из кэша, потом её надо перепроверить на сервере. `ETag` равен самому `id`, то есть меняется не содержимое, а только доступ к нему. На `If-None-Match` с этим `ETag` сервер отвечает `304` без тела **[живой ответ 17.12]**.
- Видимость повторяет видимость того, к чему картинка прикреплена (картинки темы «следуют видимости профиля»).
- Адрес строится как `"/api/v1/media/" + encodeURIComponent(id)`; сайт рисует картинку только если id похож на UUID.
- Картинки в комментариях сайт грузит через `fetch(url, {credentials:"same-origin", mode:"same-origin", redirect:"error"})` и проверяет, что `Content-Type` начинается с `image/`; при `429` или `5xx` — повтор через 1,5–2 с.
- В HTML/CSS профиля адрес `/api/v1/media/<uuid>` разрешён как относительный (см. [site-limits.md](site-limits.md)).

## GET /media/blocked-avatar/{user_id}

**[из кода]**; **[живой ответ]** для не заблокированного человека — `404 "Image not found."`, без входа — `401` **[живой ответ 17.12]**. Аватар человека из вашего списка блокировок (страница `/blocks`), когда обычный `avatar_id` вам больше не отдаётся.
