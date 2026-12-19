# Latest build

- Result: **success**
- Run: https://github.com/L0n35/fin-vs-history-in-order/actions/runs/50484485372 (schedule)
- Commit: 1acd074
- Finished: 2026-12-19 11:58 UTC

## Fin vs History, in order

**212** episodes in the feed · **201** dated across **73** series · **11** not dated yet

**103** bonus episodes from Spotify · **60** filed with their main series · the rest in **31** bonus series · **6** not dated yet

Links: **212** on YouTube · **212** on Spotify · **0** with neither

### Not dated yet

Add a series for each of these to `lib/series.mjs` (bonus ones to `BONUS_SERIES`):

| Series in title | Bonus? | Episodes | Example title |
| --- | --- | --- | --- |
| Film Club | Bonus | 1 | Film Club: Frost/Nixon |
| Watergate |  | 2 | Every Man Needs His Own Einsatzgruppen \| Watergate (Part 3/4) |
| Fear and Loathing | Bonus | 1 | Fear and Loathing: On The Campaign Trail '72 |
| Richard Nixon |  | 2 | Tricky Dick’s Cuck Taxi Service \| Richard Nixon (Part 1/4) |
| Kung Fu | Bonus | 1 | Kung Fu |
| Emperor Wu of Han |  | 1 | Don’t Judge Me By My Worst Uncle \| Emperor Wu of Han (Part 2) |
| The Han Dynasty |  | 1 | Confucius Say No Daggering \| The Han Dynasty (Part 1) |
| Jehovah's Witnesses | Bonus | 1 | Jehovah's Witnesses |
| The Old Testament |  | 3 | Post-Nut Clarity Separates Man From Beast \| The Old Testament (Part 1/3) |
| The Family of Franz Ferdinand | Bonus | 1 | The Family of Franz Ferdinand |
| The Assassination of Franz Ferdinand |  | 2 | Serbs Don’t Control The Weather \| The Assassination of Franz Ferdinand (Part 1) |
| Ned Kelly | Bonus | 1 | Ned Kelly (with Damien Power) |

Template:

```js
{
  id: 'new-series', name: 'Film Club', short: 'Short',
  title: /Film Club/i, range: [1900, 1950],
  parts: { 1: [1900, 1925], 2: [1925, 1950] },
},
```

## Feed and link log

```
Saved 212 episodes to data/episodes.json
YouTube: also read 1038 uploads from FinTaylor (UCcQdXzWsosXv_e_wpfZHZlw)
YouTube: Fin vs History has 31 playlists; 1142 videos checked, 221 full-length episodes
YouTube: found 221 episodes, matched 212 of 212.
Spotify: found 318 episodes, matched 212 of 212.
Spotify: 103 bonus (Patreon) episodes.
```

## Install and tests (last 40 lines each)

```

> postinstall
> nuxt prepare

◆ Types generated in .nuxt.

added 522 packages, and audited 524 packages in 11s

128 packages are looking for funding
  run `npm fund` for details

14 vulnerabilities (1 low, 10 moderate, 2 high, 1 critical)

To address all issues, run:
  npm audit fix

Run `npm audit` for details.
---
# pass 38
# fail 0
```

## End of the build log

```
Building Nuxt for production...
● Loading Nuxt config
● Nuxt 4.6.4 (with Nitro 2.13.6, Vite 8.3.7 and Vue 3.5.45)
● Setting up modules
● Preparing app
● Nitro preset: static
● Generating types
● Bundling client
[info] Building client...
[info] [36mvite v8.3.7 [32mbuilding client environment for production...[36m[39m
transforming...
✓ 159 modules transformed.
rendering chunks...
computing gzip size...
[info] node_modules/.cache/nuxt/.nuxt/dist/client/manifest.json                   1.23 kB │ gzip:   0.34 kB
node_modules/.cache/nuxt/.nuxt/dist/client/_nuxt/error-500.CmR4p1fc.css    1.95 kB │ gzip:   0.72 kB
node_modules/.cache/nuxt/.nuxt/dist/client/_nuxt/error-404.DpKY_dMl.css    2.70 kB │ gzip:   0.92 kB
node_modules/.cache/nuxt/.nuxt/dist/client/_nuxt/entry.DwYtPXjH.css       10.64 kB │ gzip:   3.27 kB
node_modules/.cache/nuxt/.nuxt/dist/client/_nuxt/BDNMzG2s.js               0.08 kB │ gzip:   0.09 kB
node_modules/.cache/nuxt/.nuxt/dist/client/_nuxt/B-YzU-5o.js               2.68 kB │ gzip:   1.18 kB
node_modules/.cache/nuxt/.nuxt/dist/client/_nuxt/CIq9SQL8.js               9.98 kB │ gzip:   4.02 kB
node_modules/.cache/nuxt/.nuxt/dist/client/_nuxt/Caveqe-N.js             409.05 kB │ gzip: 119.63 kB

[info] [32m✓ built in 566ms[39m
[success] Client built in 580ms
● Bundling server
[info] Building server...
[info] [36mvite v8.3.7 [32mbuilding ssr environment for production...[36m[39m
transforming...
✓ 88 modules transformed.
rendering chunks...
[info] node_modules/.cache/nuxt/.nuxt/dist/server/_nuxt/error-404-styles.BF-pIkoo.mjs            0.08 kB
node_modules/.cache/nuxt/.nuxt/dist/server/_nuxt/error-500-styles.BipnMLxW.mjs            0.08 kB
node_modules/.cache/nuxt/.nuxt/dist/server/styles.mjs                                     0.33 kB
node_modules/.cache/nuxt/.nuxt/dist/server/_nuxt/_plugin-vue_export-helper-DjkACiAr.js    0.24 kB
node_modules/.cache/nuxt/.nuxt/dist/server/_nuxt/error-500-styles-1.mjs-CdLClIq9.js       2.32 kB │ map:   0.09 kB
node_modules/.cache/nuxt/.nuxt/dist/server/_nuxt/error-404-styles-1.mjs-rcIgKBzA.js       3.07 kB │ map:   0.09 kB
node_modules/.cache/nuxt/.nuxt/dist/server/_nuxt/error-500-Byddyd6y.js                    3.66 kB │ map:   4.73 kB
node_modules/.cache/nuxt/.nuxt/dist/server/_nuxt/error-404-B0CHB6xE.js                   18.70 kB │ map:  36.53 kB
node_modules/.cache/nuxt/.nuxt/dist/server/server.mjs                                   335.10 kB │ map: 233.69 kB

[info] [32m✓ built in 297ms[39m
[success] Server built in 305ms
● Building Nitro server
[info] [nitro] Initializing prerenderer
[info] [nitro] Prerendering 3 initial routes with crawler
[log] [nitro] [90m  ├─ /200.html (59ms)[39m
[log] [nitro] [90m  ├─ /404.html (60ms)[39m
[log] [nitro] [90m  ├─ / (65ms)[39m
[log] [nitro] [90m  ├─ /fin-vs-history-in-order/_payload.json?_b=b8017c1b-5f7e-4550-b169-a40b48fc675b (5ms)[90m (skipped)[90m[39m
[log] [nitro] [90m  ├─ /_payload.json (6ms)[39m
[info] [nitro] Prerendered 4 routes in 1.116 seconds
[success] [nitro] Generated public [36m.output/public[39m
[success] [nitro] You can preview this build using `npx serve .output/public`
config 182ms · modules 35ms · app 317ms · types 320ms · client 876ms · server 306ms · nitro 1.17s
◆ ✨ You can now deploy .output/public to any static hosting! (3.21s)
```
