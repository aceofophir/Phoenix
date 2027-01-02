<img width="586" height="879" alt="pnx" src="https://github.com/user-attachments/assets/52ea4d94-841b-4736-aa28-e8ace4899c4c" />

# Phoenix

An ExpressJS-style web microframework for [OphirScript](https://github.com/aceofophir/ophirscript).

```javascript
import { phoenix, json, multipart } from "./phoenix/phoenix"

const app = phoenix()
const upload = multipart({ dest: "uploads", limits: { fileSize: 5_000_000 } })

app.use(json())
app.get("/hello/:name", (req, res) => res.json({ hello: req.params.name }))
app.post("/avatar", upload.single("avatar"), (req, res) => {
  res.status(201).json({ file: req.file?.originalname, size: req.file?.size })
})
app.listen(3000, (port) => console.log(`listening on ${port}`))
```

Run from this folder:

```sh
ophir examples/app.oph     # then open http://127.0.0.1:3000
ophir tests/test.oph       # end-to-end tests, needs curl
```

Copy the `phoenix/` folder into your project and import it by relative path.

## Differences from Express

| Express | Phoenix |
|---|---|
| `const app = express()` | `const app = phoenix()` |
| `express.Router()` | `Router()` |
| `express.json()`, `express.urlencoded()`, `express.text()` | `json()`, `urlencoded()`, `text()` |
| `express.static(dir)` | `serveStatic(dir)` (`static` is a keyword) |
| `multer({ dest })` | `multipart({ dest })` |
| `req.body` is `undefined` without a parser | `null`; the raw text is in `req.rawBody` |
| `if (x)` | conditions must be booleans: `if (x != null)` |

## API

**App and router:** `use([path], ...fns or routers)`, `get`, `post`, `put`, `patch`, `delete`, `head`,
`options`, `all`, `route(path)`. `app.listen(port, [host], [callback])` returns `{ port, close }`.
`Router({ mergeParams: true })` lets a router see the parameters of its mount path.

**Paths:** `/users/:id`, `/page/:n?`, `/files/*` or `/files/*path`. Matching ignores case and a
trailing slash. There are no regex routes.

**Flow:** `next()`, `next(err)`, `next("route")`, `next("router")`. Error handlers take
`(err, req, res, next)`. Errors thrown in `async` handlers are caught. `new HttpError(status, message)`
sets the response status. Messages of 500-level errors are logged, not sent.

**req:** `method`, `path`, `baseUrl`, `originalUrl`, `params`, `query`, `headers`, `cookies`,
`hostname`, `body`, `rawBody`, `file`, `files`, `get(name)`, `is(type)`. Repeated query or form keys
become arrays. You can attach your own properties, such as `req.user`.

**res:** `status`, `set`, `get`, `type`, `send`, `json`, `sendStatus`, `redirect`, `cookie`,
`clearCookie`, `sendFile(path, { root })`, `download`, `attachment`, `end`, `locals`.

Pass user input to `sendFile` only together with `root`.

**Middleware:** `logger()`, `json({ limit })`, `urlencoded({ limit })`, `text({ type, limit })`,
`serveStatic(dir, { index, maxAge, dotfiles })`.

## Multipart

```javascript
const upload = multipart({
  dest: "uploads",                  // omit to keep files in memory (file.buffer)
  limits: { fileSize: 2_000_000, files: 4, fields: 20, fieldSize: 10_000, parts: 50 },
  fileFilter: (req, file) => file.mimetype.startsWith("image/"),
})
upload.single("avatar")             // req.file
upload.array("photos", 4)           // req.files (array)
upload.fields([{ name: "cv", maxCount: 1 }, { name: "photos" }])   // req.files[name]
upload.any()                        // req.files (array)
upload.none()                       // text fields only
```

Each file has `fieldname`, `originalname`, `mimetype`, `size` (bytes), and either `buffer` or
`path`, `filename` and `destination`. Saved files get random names. `originalname` and `mimetype`
come from the client, so do not trust them. Nothing is written if the request breaks a limit.

## Limits that come from Ophir

- A request body can be at most 10 MB, and is held in memory.
- Chunked request bodies are not supported. Phoenix answers `411`.
- `Expect: 100-continue` is not answered, so `curl` waits about 1 second on uploads over 1 MB.
- Requests are read one at a time, so a slow upload delays everyone else.
- No TLS or keep-alive. Put a reverse proxy in front for anything public.

Not included: view engines, `app.param`, automatic `OPTIONS`/`405`, ETags and range requests.

Several cookies are sent as differently capitalised `set-cookie` headers, because Ophir takes
headers as an object. This is valid HTTP.
