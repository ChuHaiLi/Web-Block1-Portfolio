# Web-Block1-Portfolio

Static team portfolio website built with HTML5, CSS3 and vanilla JavaScript, hosted locally with [Caddy](https://caddyserver.com/) (Block 2).

## Run and stop (Caddy)

1. Install Caddy:

   | OS | Command |
   |---|---|
   | Windows | `winget install CaddyServer.Caddy` |
   | macOS | `brew install caddy` |
   | Linux | `sudo apt install caddy` |

2. **Run**: open a terminal **in this project directory** (the `Caddyfile` uses it as document root) and run:

   ```sh
   caddy run
   ```

3. Open <http://localhost:8080> (or <http://127.0.0.1:8080>).

4. **Stop**: press `Ctrl+C` in the terminal running `caddy run`.
   If the server was started in the background with `caddy start`, stop it with `caddy stop`.

## Server configuration

| Decision | Value |
|---|---|
| Web server | Caddy v2 (no framework dev server) |
| Address / port | `http://localhost:8080`, `http://127.0.0.1:8080` |
| Document root | project directory (`root * .`) |
| Hidden from HTTP | `.git/`, `Caddyfile`, `*.md`, `.gitkeep`, `evidence/` → respond `404` |
| Compression | `gzip`, `zstd` |
| Access log | one line per request printed in the terminal |
| Error page | `404.html` for missing resources |

## URL → file mapping

Caddy maps the request path to a file under the document root:

| Request URL | File served | Content-Type |
|---|---|---|
| `/` | `index.html` | `text/html; charset=utf-8` |
| `/style.css` | `style.css` | `text/css; charset=utf-8` |
| `/script.js` | `script.js` | `application/javascript` |
| `/images/heroimage.jpg` | `images/heroimage.jpg` | `image/jpeg` |
| `/does-not-exist` | *(no file)* → `404.html` | `404 Not Found` |
| `/.git/config` | *(hidden)* → `404.html` | `404 Not Found` |

## One observed request/response

With DevTools → Network open (*Disable cache* on) and a page reload, the browser requests the document, then the CSS, JS and three images it references. All return `200`. Typing a wrong URL returns `404` with the custom error page.

Example: the stylesheet request:

```http
GET /style.css HTTP/1.1
Host: localhost:8080
Accept-Encoding: gzip, deflate, br, zstd

HTTP/1.1 200 OK
Content-Type: text/css; charset=utf-8
Content-Encoding: gzip
Etag: "…-gzip"
Last-Modified: …
Vary: Accept-Encoding
Server: Caddy
```

- The path `/style.css` is resolved to the file `./style.css`, and the `Content-Type` comes from its extension.
- The file is 27,630 bytes on disk, and Caddy sends it gzip-compressed because the browser announced `Accept-Encoding: gzip`.
- On a normal (cached) reload, the browser sends `If-None-Match` with the ETag, and Caddy answers `304 Not Modified` without a body.

## Public hosting

The site is also published with GitHub Pages: <https://chuhaili.github.io/Web-Block1-Portfolio/>. The report and screenshots are on branch `block2-evidence` (`evidence/public-hosting/PublicHosting.md`).
