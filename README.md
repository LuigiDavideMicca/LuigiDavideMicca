# Luigi Davide Micca

Freelance software architect focused on front-end work — e-commerce, application
modernisation and technical consulting. Based in Seville, working across Europe
in English, Italian and Spanish.

**Website → [luigimicca.com](https://luigimicca.com)** · [LinkedIn](https://www.linkedin.com/in/luigi-davide-micca-a8bb308b/) · [npm](https://www.npmjs.com/~luigi-micca)

## Open source

**[borgo](https://github.com/LuigiDavideMicca/borgo)** — a self-hosted React framework: file-based React pages rendered by Bun, API routes in Go with their TypeScript types generated from the Go source, one Go binary at the public edge. MIT, on npm as [`borgo-framework`](https://www.npmjs.com/package/borgo-framework) and [`create-borgo`](https://www.npmjs.com/package/create-borgo). [Its site](https://borgo.luigimicca.com) · [The story of building it](https://luigimicca.com/en/work/borgo-open-source-framework).

**[piazza](https://github.com/LuigiDavideMicca/piazza)** — workspace chat you host yourself: rooms, private rooms, direct conversations, files, search and presence, with four roles per workspace. One command to run, no seat pricing, nothing leaves your server. Built on borgo, AGPL-3.0. [Try it](https://piazza.luigimicca.com) · [What a working app still lacked before strangers could use it](https://luigimicca.com/en/blog/the-app-worked-then-i-had-to-host-it).

Persistent state, one call, for every major front-end stack — three small
zero-dependency packages that share the same storage format:

| Package | For | |
| --- | --- | --- |
| [`smart-state`](https://github.com/LuigiDavideMicca/smart-state) | React / Next.js | ~3 kB, `useSyncExternalStore`, no provider, per-request on the server |
| [`vue-smart-state`](https://github.com/LuigiDavideMicca/vue-smart-state) | Vue 3 | ~2.4 kB, React-style tuple API, same-tab and cross-tab sync |
| [`nuxt-smart-state`](https://github.com/LuigiDavideMicca/nuxt-smart-state) | Nuxt 3/4 | auto-imported, server → client payload |

## Writing

I write about front-end architecture, performance and the business side of
software on [luigimicca.com/blog](https://luigimicca.com/en/blog) — in three languages.
