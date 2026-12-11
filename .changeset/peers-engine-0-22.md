---
"@qtsurfer/indicators-pro": patch
---

Accepts `@qtsurfer/core` and `@qtsurfer/indicators` `0.22.0` as peers, besides `0.16.x` to `0.21.x`: the peer range is now `^0.16.0 || ^0.17.0 || ^0.18.0 || ^0.19.0 || ^0.20.0 || ^0.21.0 || ^0.22.0`. The range is widened before the engine release so the two can be installed together as soon as `0.22.0` is published.

`ConnorsRsiRTIndicator` with `sma = true` takes its simple averages from the installed `@qtsurfer/indicators`: averages over blocks up to `0.21.x`, sliding averages from `0.22.0`, so its values differ between the two. Without the flag it uses Wilder's averages, as before.
