# Mithril.js

[![npm Version](https://img.shields.io/npm/v/@talyaron1/mithril.svg)](https://www.npmjs.com/package/@talyaron1/mithril) &nbsp;
[![License](https://img.shields.io/npm/l/mithril.svg)](https://github.com/MithrilJS/mithril.js/blob/main/LICENSE) &nbsp;
[![npm Downloads](https://img.shields.io/npm/dm/@talyaron1/mithril.svg)](https://www.npmjs.com/package/@talyaron1/mithril) &nbsp;
[![Build Status](https://img.shields.io/github/actions/workflow/status/talyaron/mithril.js/.github%2Fworkflows%2Ftest.yml?branch=main)](https://github.com/talyaron/mithril.js/actions) &nbsp;
[![Donate at OpenCollective](https://img.shields.io/opencollective/all/mithriljs.svg?colorB=brightgreen)](https://opencollective.com/mithriljs) &nbsp;
[![Zulip, join chat](https://img.shields.io/badge/zulip-join_chat-brightgreen.svg)](https://mithril.zulipchat.com/)

> **This is a fork.** [talyaron/mithril.js](https://github.com/talyaron/mithril.js) is Mithril.js v2 with bug fixes that are not in an upstream release. The API is unchanged. See the [list of changes](docs/recent-changes.md), and [Installation](#installation) below.

- [What is Mithril.js?](#what-is-mithriljs)
- [Installation](#installation)
- [Documentation](#documentation)
- [Getting Help](#getting-help)
- [Contributing](#contributing)

## What is Mithril.js?

A modern client-side JavaScript framework for building Single Page Applications. It's small (<!-- size -->9.15 KB<!-- /size --> gzipped), fast and provides routing and XHR utilities out of the box.

Mithril.js is used by companies like Vimeo and Nike, and open source platforms like Lichess 👍.

Mithril.js supports Firefox ESR, and the last two versions of Firefox, Edge, Safari, and Chrome. No polyfills required. 👌

## Installation

This fork is published on npm as [`@talyaron1/mithril`](https://www.npmjs.com/package/@talyaron1/mithril).

### npm

Install it under the name `mithril`:

```bash
npm install mithril@npm:@talyaron1/mithril
```

With yarn or pnpm:

```bash
yarn add mithril@npm:@talyaron1/mithril
```

```bash
pnpm add mithril@npm:@talyaron1/mithril
```

That adds this line to your `package.json`:

```json
"dependencies": {
	"mithril": "npm:@talyaron1/mithril@^2.4.0"
}
```

Because the package is installed under the name `mithril`, your code does not change, and other packages that depend on `mithril` use this fork too:

```js
import m from "mithril"
import Stream from "mithril/stream"
```

If your app already uses the upstream `mithril` package, run the same install command: it replaces the upstream package with this fork.

### TypeScript

The type definitions from DefinitelyTyped work with this fork, as long as it is installed under the name `mithril`:

```bash
npm install @types/mithril --save-dev
```

### CDN

```html
<!-- Development: whichever you prefer -->
<script src="https://unpkg.com/@talyaron1/mithril/mithril.js"></script>
<script src="https://cdn.jsdelivr.net/npm/@talyaron1/mithril/mithril.js"></script>

<!-- Production: whichever you prefer -->
<script src="https://unpkg.com/@talyaron1/mithril/mithril.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/@talyaron1/mithril/mithril.min.js"></script>
```

### From GitHub

To install straight from this repository, pinned to a release tag:

```bash
npm install mithril@github:talyaron/mithril.js#v2.4.1-fork
```

### The upstream package

The original package, without the fixes in this fork, is [`mithril`](https://www.npmjs.com/package/mithril): `npm install mithril`.

The ["Getting started" guide](https://mithril.js.org/#getting-started) is a good place to start learning how to use Mithril.js.

## Documentation

Documentation lives on [mithril.js.org](https://mithril.js.org).

You may be interested in the [API Docs](https://mithril.js.org/api.html), a [Simple Application](https://mithril.js.org/simple-application.html), or perhaps some [Examples](https://mithril.js.org/examples.html).

## Getting Help

Mithril.js has an active & welcoming community on [Zulip](https://mithril.zulipchat.com/), or feel free to ask questions on [Stack Overflow](https://stackoverflow.com/questions/tagged/mithril.js) using the `mithril.js` tag.

## Contributing

There's a [Contributing FAQ](https://mithril.js.org/contributing.html) on the Mithril.js site that hopefully helps, but if not definitely hop into the [Zulip stream](https://mithril.zulipchat.com/) and ask away!

---

Thanks for reading!

🎁
