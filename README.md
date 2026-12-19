# Cardio Isles – Website

Website of the iPhone and Apple Watch app Cardio Isles by TEKNEIO: <https://cardioisles.tekneio.com/>

Static pages without external fonts, scripts or trackers.

| Page | File |
|---|---|
| Home, English | `index.html` (generated) |
| Home, German | `de/index.html` (source for layout and German text) |
| Privacy policy, English and German | `privacy.html` (`#en`, `#de`) |
| Help and FAQ, English and German | `support.html` (`#en`, `#de`) |
| Legal notice, English and German | `legal.html` (`#en`, `#de`) |

## Build

The English home page is generated from the German one and the English texts in `tools/en.json`:

```sh
node tools/build-en.mjs
```

Run it in the repository root after every change to `de/index.html` or `tools/en.json`. Do not edit `index.html` or `en/index.html` by hand.

## Contact

hello@tekneio.com
