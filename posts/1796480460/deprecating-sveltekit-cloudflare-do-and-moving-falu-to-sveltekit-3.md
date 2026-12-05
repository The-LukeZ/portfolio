---
title: Moving Falu to SvelteKit 3, and deprecating sveltekit-cloudflare-do
date: 2026-12-05T15:21:00+01:00
summary: I was updating the Falu dashboard to SvelteKit 3 and deprecated sveltekit-cloudflare-do on the way because adapter-cloudflare 9 broke it, and a small custom Worker entry can replace it.
project: falubot
image: null
draft: false
updated: 2026-12-05T15:21:17+01:00
---

I moved the Falu dashboard to SvelteKit 3. The update covered:

- SvelteKit 3 with adapter-cloudflare 9
- Paraglide JS 3 and mdsvex 1
- Every other dependency bumped to its latest version, including CI

Nothing should look different from the outside, which is the best outcome for a migration.

On the way I deprecated `sveltekit-cloudflare-do`. It added Durable Object exports to the Worker that SvelteKit's Cloudflare adapter builds. Adapter 9 breaks the way it worked:

- The adapter now ships the Worker unbundled. The `.ts` file the package re-exported from can't be resolved anymore, so the Worker crashes at startup.
- The Vite plugin ran before the adapter wrote its output, so it never found the file to patch.

The fix turned out to be small enough to live in each project. Write your own `src/worker.ts` that re-exports your Durable Objects and forwards `fetch` to the adapter's Worker, then let wrangler bundle it. The README shows the whole setup. 0.2.x still works with adapter 8 and older.
