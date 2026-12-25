---
'@redocly/client-generator': patch
'@redocly/respect-core': patch
'@redocly/cli': patch
---

Fixed an issue where `respect` and the CLIs created by the `cli` generator failed when the Basic Auth username or password contained characters outside Latin-1, such as `€`.
Accented characters, such as `é`, are now sent as UTF-8 by `respect` and redacted in the `--dry-run` output of the generated CLIs.
