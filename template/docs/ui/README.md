# Interface

The look and behavior shared by [Brisa](https://github.com/verano-studio/brisa) and [Tierra](https://github.com/verano-studio/tierra) is rounded cards on a darker window, a soft glow in the app's color, and glass for what floats.

{{NAME}} follows these docs. `app/client/` starts with the window, its border, the glass, Settings and Updates already working. The rest is described here for when it is needed. The look works for any web page. If {{NAME}} has no interface, delete `app/`, this folder and its row in [../README.md](../README.md).

| Doc | What it covers |
| --- | --- |
| [tokens.md](tokens.md) | Colors of the three themes, radius, gap, fonts |
| [layout.md](layout.md) | Title bar, cards, rail, saved layouts |
| [controls.md](controls.md) | Text, buttons, forms, lists |
| [menus.md](menus.md) | Menus, dialogs, search, shortcuts |
| [glass.md](glass.md) | The see-through surface of what floats |
| [glow.md](glow.md) | The colors behind the cards |
| [narrow.md](narrow.md) | Cards and windows with little room |
| [tasks.md](tasks.md) | Progress, errors and other feedback |
| [settings.md](settings.md) | The Settings dialog and its file |
| [updates.md](updates.md) | Updating from Settings, and building here |
| [speed.md](speed.md) | Motion, redraws, long lists |
| [window.md](window.md) | Frameless windows, corners, scrollbars per system |
| [logo.md](logo.md) | How to draw the mark |

## Principles

- **One file of tokens.** A component never holds a color of its own.
- **One accent.** It marks focus, selection and the main action, and nothing else.
- **The work comes first.** Editors, 3D views, terminals and pictures stay solid. Glow and glass are for what is around them.
- **Everything is a card** that the person can move, resize and close.
- **Nothing pops up on its own.** Work in the background reports in its place.

## Changing it

People decide the look. An agent that needs something these docs do not cover picks the nearest existing pattern and says so in the pull request. A new pattern is added here in the same pull request.
