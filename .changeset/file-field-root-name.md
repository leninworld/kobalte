---
"@kobalte/core": patch
---

`FileField` now submits its files under its own `name`. Before, only a `name` on `FileField.HiddenInput` worked. If you set `name` on `FileField` and also append its files to the form data yourself, remove one of the two, or they are sent twice.
