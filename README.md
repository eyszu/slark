<img width="350" height="262" alt="Serrated Warblade at Sunset" src="https://github.com/user-attachments/assets/d30c0aa9-e8ef-4750-b36a-fe91d322435e" />

# slark

A web microframework for [Blood](https://github.com/anomalyco/blood) inspired by EspressJS

Built and tested with **Blood 0.0.23** on Linux x86-64.
It sits on Blood's `pkg/http` server.

> Blood is early pre-alpha and breaks compatibility between releases, so this pins 0.0.23.

## Run

```sh
blood pkg lock
blood test
blood run example.main        # http://127.0.0.1:3000
curl -F title=hi -F docs=@photo.jpg http://127.0.0.1:3000/upload
```

## Use

```blood
namespace example

struct Store { hits: u64 = 0 }

fn hello(mut req: slark.Request, mut res: slark.Response, mut db: Store) {
    db.hits += 1
    res.send("hello ${req.param("name") ?? "world"}, hit ${db.hits}")
}

pub fn main() fails { std.sys.IoError } {
    provide { std.sys.Host } {
        let app = slark.new(Store {})
        app.get("/hello/:name", hello)
        app.listen(3000)?
    }
}
```

## ExpressJS to slark

| ExpressJS | slark |
|---|---|
| `express()` | `slark.new(state)` |
| `app.get/post/put/patch/delete/all` | same names |
| `app.use(fn)` / `app.use("/p", fn)` | `app.use(f)` / `app.use_at("/p", f)` |
| `app.use("/api", router)` | `app.mount("/api", router)` |
| `next()` / `next(err)` | `res.next()` / `res.fail(code, msg)` |
| error middleware | `app.on_error(f)` |
| `req.params.id` / `req.query.q` | `req.param("id")` / `req.query("q")` |
| `req.body.x` | `req.field("x")` or `req.json<T>()` |
| `req.files` (multer) | `req.files` / `req.file("name")`, built in |
| `res.status(201).json(x)` | `res.status(201)` then `res.json(x)` |
| `res.send/set/redirect/cookie` | same names, plus `send_bytes`, `send_status`, `type` |
| `res.locals` | `req.set_local` / `req.local` |
| `file.mv(path)` | `res.save(path, data)` |
| supertest | `app.inject("GET", "/x")` |

Patterns take `:name` and a final `*`.

## Multipart

```blood
fn upload(mut req: slark.Request, mut res: slark.Response, mut db: Store) {
    let .Some(f) = req.file("avatar") else {
        res.fail(400, "avatar is required")
        return
    }
    let name = f.safe_name()
    res.save("uploads/$name", f.data.clone())
    res.send("got ${f.size()} bytes")
}
```

Set limits before `listen`:

| Setting | Default | Over it |
|---|---|---|
| `app.max_body` | 10 MiB | 413 (server only, not `inject`) |
| `app.limits.max_file_size` | 5 MiB | 413 |
| `app.limits.max_field_size` | 64 KiB | 413 |
| `app.limits.max_parts` | 100 | 413 |
| `app.limits.max_part_header` | 8 KiB | 431 |

## Where it differs from ExpressJS

- **Handlers are named functions (or closures that capture nothing) and can't do I/O.** Blood
  doesn't let a stored function capture variables or use services. Keep data in the app's
  `state`, the third handler argument. There is no way to call a database or read a file
  from a handler.
- **`res.save` is deferred.** The server writes the file after the handler returns, around the
  time the response goes out. A failed write is only logged, so a `201` doesn't prove the file
  is on disk. Saving to an existing name overwrites it.
- **`next()` doesn't call onwards.** It marks the request as passed, and the next handler runs
  after yours returns. Code can't run "after" the rest of the chain.
- **Uploads are held in memory.** There is no streaming to disk.
- **One thread.** A slow handler delays every other connection.
- **A runtime trap (bad index, overflow) stops the whole process.** Run it under a supervisor.
- No static file serving, TLS setup, sessions or graceful shutdown.
- Cookies are `Secure` by default, so some clients won't return them over plain HTTP.
