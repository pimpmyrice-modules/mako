# mako pimp-module

[PimpMyRice](https://github.com/daddodev/pimpmyrice) module for [mako](https://github.com/emersion/mako).

## Set up

```bash
pimp module install mako
```

On every theme apply the module writes `pimp` to `$XDG_CONFIG_HOME/mako`, which defaults to `~/.config/mako`, then runs `makoctl reload` when mako is running. The file sets the font, colors, border, margins, padding and size, and a border in the theme's `destructive` color for critical notifications.

Add this line near the top of mako's `config`, before any `[criteria]` section. mako needs a full path, so if you set `XDG_CONFIG_HOME`, use that folder instead of `~/.config`:

```
include=~/.config/mako/pimp
```
