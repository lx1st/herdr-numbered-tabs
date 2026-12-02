# herdr-numbered-tabs

A [Herdr](https://herdr.dev) plugin that shows each tab's position (`1:`, `2:`, ...) in its label, so you can see at a glance which `prefix+1..9` key jumps to it.

```
before:  ssh   notes   paper   build
after:   1:ssh 2:notes 3:paper 4:build
```

Numbers are recomputed whenever a tab is created, closed, moved or renamed, so they always match the current order.

## Install

Requires Herdr >= 0.7.0 and `python3` on Linux or macOS.

```sh
herdr plugin install lx1st/herdr-numbered-tabs
```

To renumber by hand (for example right after installing):

```sh
herdr plugin action invoke lx1st.numbered-tabs.sync
```

## How it works

`herdr-numbered-tabs` lists the tabs of every workspace in the current session and renames each one to `<position>:<label>` with `herdr tab rename`.

- An existing `N:` prefix is stripped before the new one is added, so running it again is harmless.
- Herdr's default auto-named labels (a bare number) become just the position.
- Tabs whose label is already correct are left alone, so the `tab.renamed` event it triggers stops after one pass.
- If you rename a tab yourself, type only the name; the number is added back.

It can also be run directly: `./herdr-numbered-tabs [--session NAME]`.

## Why not use the tab `number` field?

Herdr's tab `number` is a stable id that keeps increasing and is never reused after a tab closes, so it drifts away from the tab's position. Upstream decided not to show position numbers in the UI ([herdrdev/herdr#3958](https://github.com/herdrdev/herdr/issues/3958)); this plugin does it through the public CLI instead.

## Uninstall

```sh
herdr plugin uninstall lx1st.numbered-tabs
```

Labels already renamed keep their `N:` prefix until you rename them.

## License

MIT
