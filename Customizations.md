## Overview
Inside `_customizations` there are 2 folders:

- `#alternatives` contain elements from older versions of Woolen's HUD, seen in his older videos.

- `#customizations` contain various customizations that Woolen doesn't use, but may be helpful.

## How to enable
Both folders have an `#enabled` folder inside. Drag and drop any customization and alternative you want enabled to this folder.

> [!NOTE]
> Some customizations/alternatives may require copying the `materials` folder to the main HUD folder to work properly. Customizations that require this have a text file inside indicating it.
> <details>
> <summary>Where copying the <code>materials</code> folder is mandatory</summary>
>
> ### #customizations
> - [More Themed Elements](https://github.com/Beventar/WoolHUD/wiki/More-Themed-Elements)
> - [Cleaner Buildings Panels](https://github.com/Beventar/WoolHUD/wiki/Cleaner-Buildings-Panels)
> - buildings panel v2
>
> ### #alternatives
> - [Main Menu](https://github.com/Beventar/WoolHUD/wiki/Main-Menu) ONLY IF ON LINUX
> </details>
> <details>
> <summary>Where copying the <code>materials</code> folder is optional</summary>
>
> ### #alternatives
> - [Control Point](https://github.com/Beventar/WoolHUD/wiki/Control-Point)
> </details>

## Example
1. Navigate to [`WoolHUD/_customizations/#alternatives`](https://github.com/Beventar/WoolHUD/tree/main/_customizations/%23alternatives).

2. Move the [`control point`](https://github.com/Beventar/WoolHUD/tree/main/_customizations/%23alternatives/control%20point) folder into the [`#enabled`](https://github.com/Beventar/WoolHUD/tree/main/_customizations/%23alternatives/%23enabled) folder.

3. Open the [`control point`](https://github.com/Beventar/WoolHUD/tree/main/_customizations/%23alternatives/control%20point) folder and copy `materials`. Paste it in the main HUD directory `(tf/custom/WoolHUD)`.