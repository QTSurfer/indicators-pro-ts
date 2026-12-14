---
"@qtsurfer/indicators-pro": patch
---

Test against `@qtsurfer/indicators` and `@qtsurfer/core` 0.22.0, and regenerate the reference values of Connors RSI with `sma = true` from the Java engine. With 0.22.0 installed, the simple averages of that RSI slide over the period, so Connors RSI with `sma = true` gives different values than with 0.21.0 and before; the default (Wilder's averages) does not change. The peer range is the same.
