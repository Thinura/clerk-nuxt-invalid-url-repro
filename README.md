# @clerk/nuxt: `clerkMiddleware` returns 500 "Invalid URL" for paths starting with `//`

A minimal Nuxt 4 app showing that `clerkMiddleware()` from `@clerk/nuxt/server` throws an
unhandled `TypeError: Invalid URL` when the request path starts with `//` followed by a character
that is not valid in a URL host, such as `%5c`, `%`, `[`, `^`, `|`, `<` or a space. The server
answers **500** instead of 400 or 404.

## Cause

`toWebRequest` builds the request URL with:

```js
new URL(event.node.req.url || '', `${protocol}://clerk-dummy`)
```

A path like `//%5coast.me` is a protocol-relative URL, so `new URL` parses `%5coast.me` as the
host and throws. The call runs before the `try/catch` in `clerkMiddleware`, so the existing
`isMalformedURLError` → 400 handling (which only wraps `handler?.(event)`) never sees it.

## Steps

```bash
npm install
cp .env.example .env   # any test keys work; the request fails before any key is used
npm run build
npm start              # http://localhost:3000
```

In another terminal:

```bash
curl -s -o /dev/null -w '%{http_code}\n' --path-as-is 'http://localhost:3000//%5coast.me'
```

`--path-as-is` stops curl from normalising the path, the way a scanner's raw request arrives.

To run without real keys:

```bash
NUXT_PUBLIC_CLERK_PUBLISHABLE_KEY="pk_test_$(printf 'example.clerk.accounts.dev$' | base64)" \
NUXT_CLERK_SECRET_KEY=sk_test_dummy npm start
```

## Results

| Path            | With `clerkMiddleware` | Without it (`server/middleware/clerk.ts` removed) |
| --------------- | ---------------------- | ------------------------------------------------- |
| `/`             | 200                    | 200                                               |
| `//%5coast.me`  | **500**                | 404                                               |
| `/api/x`        | 200                    | 200                                               |

Server log with the middleware:

```
TypeError: Invalid URL
    at new URL (node:internal/url)
    at toWebRequest (@clerk/nuxt/dist/runtime/server/utils.js)
    ...
  code: 'ERR_INVALID_URL',
  input: '//%5coast.me'
```

Nuxt itself returns 404 for this path; the 500 comes only from the Clerk middleware.

## Expected

The middleware should not crash on a malformed path: either skip auth and let the request
continue (Nuxt returns 404), or answer 400 as `isMalformedURLError` already does for handler errors.

## Environment

- `@clerk/nuxt` 3.1.33 (also seen on 2.6.16)
- `@clerk/backend` 3.33.1
- `nuxt` 4.2.0, `nitropack` 2.14.0, `h3` 1.15.11, `vue` 3.5.22
- Node 24.18.0, macOS 27.2.1 (also seen in production on Node 22, Linux)

The middleware is registered manually (`clerk.skipServerMiddleware: true` plus
`server/middleware/clerk.ts`) to match a typical app setup; the auto-registered middleware calls
the same code.
