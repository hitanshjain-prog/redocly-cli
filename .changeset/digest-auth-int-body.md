---
'@redocly/respect-core': patch
'@redocly/cli': patch
---

Fixed an issue where `respect` sent a wrong Digest response for requests with a body when the server only offered the `auth-int` quality of protection.
