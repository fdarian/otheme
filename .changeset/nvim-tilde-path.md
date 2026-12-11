---
'otheme': patch
---

Write `~/.config/otheme/generated/nvim.lua` into the `init.lua` block instead of the expanded `$HOME` path, so an `init.lua` shared across machines through a dotfiles repo no longer changes on each one.
