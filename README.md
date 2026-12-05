![Seneca](http://senecajs.org/files/assets/seneca-logo.png)
> A [Seneca.js][] data storage plugin.

# @seneca/cloudflare-do-store

[![npm version][npm-badge]][npm-url]
[![Build](https://github.com/senecajs/SenecaCloudflareDOStore/actions/workflows/build.yml/badge.svg)](https://github.com/senecajs/SenecaCloudflareDOStore/actions/workflows/build.yml)

| ![Voxgig](https://www.voxgig.com/res/img/vgt01r.png) | This open source module is sponsored and supported by [Voxgig](https://www.voxgig.com). |
|---|---|

## Description

`@seneca/cloudflare-do-store` is a [Seneca](http://senecajs.org) plugin that provides an entity data store backed by [Cloudflare Durable Objects](https://developers.cloudflare.com/durable-objects/) storage.

Durable Objects give each object instance its own persistent, strongly-consistent key-value storage (`DurableObjectStorage`). This plugin wraps that storage to expose the standard Seneca entity API (`save$`, `load$`, `list$`, `remove$`). Because DO storage is only accessible from within the Durable Object itself, the plugin accepts the storage instance directly — there is no REST or HTTP client mode.

## Install

```sh
npm install seneca@^4 @seneca/entity @seneca/cloudflare-do-store
```

Needs Seneca 4, `@seneca/entity` 29 and Node.js 24 or later.

## Usage

Inside your Durable Object class, pass `this.ctx.storage` to the plugin:

```js
import { Seneca } from 'seneca'
import CloudflareDOStore from '@seneca/cloudflare-do-store'

export class MyDO {
  constructor(ctx, env) {
    this.seneca = Seneca({ legacy: false })
      .use('@seneca/entity')
      .use(CloudflareDOStore, {
        do: { storage: ctx.storage },
      })
  }
}
```

## Options

| Option | Default | Description |
|---|---|---|
| `do.storage` | — | `DurableObjectStorage` instance (required) |
| `prefix` | `''` | Key prefix applied to all stored keys |
| `suffix` | `''` | Key suffix applied before the entity segment |
| `map` | `{}` | Custom key prefix overrides per entity canon string |
| `cmd.list.size` | `11` | Default page size for `list$` |
| `cmd.list.maxScan` | `1000` | Maximum entries scanned per `list$` or `remove$ all$` |
| `generate_id` | returns `undefined` | Function `(ent) => id` for new entities. When it returns `undefined`, the entity plugin generates the id |

## Key scheme

Keys are derived from the entity canon and id:

```
[prefix/]<canon>[/suffix]/<id>
```

| Entity canon | Key prefix (no prefix/suffix) |
|---|---|
| `foo` | `foo/` |
| `foo/bar` | `foo/bar/` |
| `zone/base/name` | `base/name/` |

Use `map` to override the prefix for a specific canon:

```js
.use(CloudflareDOStore, {
  do: { storage: ctx.storage },
  map: { '-/foo/bar': 'custom-prefix' },
})
```

## Querying

`list$` scans all keys matching the entity prefix and filters, sorts, and paginates in memory:

```js
// All entities of this type
const all = await seneca.entity('foo/bar').list$({})

// Filter by field
const red = await seneca.entity('foo/bar').list$({ color: 'red' })

// Sort, paginate, and project
const page = await seneca.entity('foo/bar').list$({
  color: 'red',
  sort$: { name: 1 },   // 1 = ascending, -1 = descending
  skip$: 10,
  limit$: 5,
  fields$: ['id', 'name'],
})
```

## Seneca compatibility

Supports Seneca **4.x**, with `@seneca/entity` 29.x.

## Native driver

```js
const { storage } = seneca.export('CloudflareDOStore/native')()
```

Returns the raw `DurableObjectStorage` instance for direct access.

## Test

The tests run on the Node.js test runner (`node:test`) with
`node:assert/strict`, on Node.js 24 or later (`.nvmrc` selects 24):

```sh
npm install
npm test
```

The tests are TypeScript. `npm test` compiles them with `src/` into
`dist-test/` with `tsc -p test`, runs them and prints a coverage report
of `src/`. Run the tests whose names match a pattern with
`TEST_PATTERN='crud' npm run test-some`.

Tests run against real Durable Object storage in
[Miniflare](https://miniflare.dev), and against an in-memory mock. They
need no Cloudflare account or credentials.

## License

Copyright (c) 2024 the Seneca Project Contributors, MIT License.

[Seneca.js]: http://senecajs.org
[npm-badge]: https://img.shields.io/npm/v/@seneca/cloudflare-do-store.svg
[npm-url]: https://npmjs.com/package/@seneca/cloudflare-do-store
