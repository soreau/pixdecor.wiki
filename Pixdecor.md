Welcome to the pixdecor wiki!

#### Pix Decoration
A highly configurable decorator plugin for Wayfire.

Defined in:

- `metadata/pixdecor.xml`

##### **Configuration**
Pixdecor options are set in the `[pixdecor]` section of `wayfire.ini` using INI-style key-value assignments:

```ini
[pixdecor]
option = value
```
All Pixdecor options belong under a single `[pixdecor]` section. The section does not need to be repeated for each option.

###### `criteria`
The value represents command criteria to affect certain windows, as follows:

```text
title [is|contains] "<string>"
app_id [is|contains] "<string>"
type is ["toplevel"|"x-or"|"unmanaged"|"background"|"panel"|"overlay"|"unknown"]
focusable is [true|false]
role is ["TOPLEVEL"|"UNMANAGED"|"DESKTOP_ENVIRONMENT"]
fullscreen is [true|false]
activated is [true|false]
minimized is [true|false]
maximized is [true|false]
floating is [true|false]
tiled-left is [true|false]
tiled-right is [true|false]
tiled-top is [true|false]
tiled-bottom is [true|false]
```

These basic criteria can be combined arbitrarily with parentheses `(...)` and the logical operators `!`, `&`, and `|`. Note that to chain three criteria together with a logical AND, parentheses are required because there is no operator precedence. For example:

```text
((critA & critB) & critC)
```

There are also the special values `all` and `none`, which always evaluate to `true` and `false`, respectively.

##### **General**

###### `pixdecor.border_size`
Sets the border size in pixels.
Accepts an integer greater than or equal to **0**. The default is **5**.
Example:
```ini
border_size = 2
```

###### `pixdecor.titlebar`
Controls when a titlebar with title text and window buttons is rendered.
The default is `always`.
- `always` — Always render the titlebar.
- `windowed` — Render the titlebar only when the window is windowed.
- `maximized` — Render the titlebar only when the window is maximized.
- `never` — Never render the titlebar.
Example:
```ini
titlebar = windowed
```

###### `pixdecor.maximized_borders`
Controls whether side and bottom decorations are rendered on maximized windows.
Accepts `true` or `false`. The default is `false`.
Example:
```ini
maximized_borders = true
```

###### `pixdecor.maximized_shadows`
Controls whether space is allocated for shadows on maximized windows.
Accepts `true` or `false`. The default is `false`.
Example:
```ini
maximized_shadows = true
```

###### `pixdecor.ignore_views`
Disables window decoration for windows matching the specified criteria.
Accepts a Wayfire criteria expression. The default is `none`.
Example:
```ini
ignore_views = (app_id contains "thunar" | app_id contains "firefox" | app_id contains "tmux")
```

###### `pixdecor.always_decorate`
Forces window decoration for windows matching the specified criteria.
Accepts a Wayfire criteria expression. The default is `none`.
Example:
```ini
always_decorate = (title contains "Bulk Rename")
```

###### `pixdecor.title_font`
Sets the font used for the titlebar. The font size determines the titlebar height.
Accepts a font description string. The default is `sans 12`.
Example:
```ini
title_font = sans 12
```

###### `pixdecor.fg_color`
Sets the window border color when the window has focus.
Accepts an RGBA color value. The default is `0.9 0.65 0.04 1.0`.
Example:
```ini
fg_color = 0.25 0.26 0.28 1.0
```

###### `pixdecor.bg_color`
Sets the window border color when the window does not have focus.
Accepts an RGBA color value. The default is `0.07 0.27 0.5 0.85`.
Example:
```ini
bg_color = 0.16 0.18 0.20 1.0
```

###### `pixdecor.fg_text_color`
Sets the titlebar text color when the window has focus.
Accepts an RGBA color value. The default is `1.0 1.0 1.0 1.0`.
Example:
```ini
fg_text_color = 1.0 1.0 1.0 1.0
```

###### `pixdecor.bg_text_color`
Sets the titlebar text color when the window does not have focus.
Accepts an RGBA color value. The default is `0.7 0.7 0.7 1.0`.
Example:
```ini
bg_text_color = 0.7 0.7 0.7 1.0
```

###### `pixdecor.title_text_align`
Sets the alignment of the titlebar text.
Possible values are `0` for left, `1` for center, and `2` for right. The default is **1** (`Center`).
Example:
```ini
title_text_align = 1
```

###### `pixdecor.overlay_engine`
Sets the overlay engine.
Possible values are `none`, `rounded_corners`, and `beveled_glass`. The default is `none`.
- `none` — None
- `rounded_corners` — Rounded Corners
- `beveled_glass` — Beveled Glass
Example:
```ini
overlay_engine = rounded_corners
```

###### `pixdecor.effect_type`
Sets the titlebar background effect.
Possible values are `none`, `smoke`, `ink`, `clouds`, `halftone`, `pattern`, `lava`, `hex`, `zebra`, `neural_network`, `hexagon_maze`, `raymarched_truchet`, `neon_pattern`, `neon_rings`, and `deco`. The default is `none`.
- `none` — None
- `smoke` — Smoke
- `ink` — Ink
- `clouds` — Clouds
- `halftone` — Halftone
- `pattern` — Pattern
- `lava` — Lava
- `hex` — Hex
- `zebra` — Zebra
- `neural_network` — Neural Network
- `hexagon_maze` — Hexagon Maze
- `raymarched_truchet` — Raymarched Truchet
- `neon_pattern` — Neon Pattern
- `neon_rings` — Neon Rings
- `deco` — Deco
Example:
```ini
effect_type = smoke
```

###### `pixdecor.effect_color`
Sets the color of the titlebar background effect.
Accepts an RGBA color value. The default is `0.88 0.11 0.14 1.0`.
Example:
```ini
effect_color = 0.88 0.11 0.14 1.0
```

###### `pixdecor.animate`
Enables animation and constant repainting of window-decoration effects. Enabling this option can use significant system resources.
Accepts `true` or `false`. The default is `false`.
Example:
```ini
animate = true
```

###### `pixdecor.rounded_corner_radius`
Sets the radius used for rounded corners.
Accepts an integer greater than or equal to **0**. The default is **5**.
Example:
```ini
rounded_corner_radius = 5
```

###### `pixdecor.shadow_radius`
Sets the radius used for window shadows.
Accepts an integer greater than or equal to **0**. The default is **10**.
Example:
```ini
shadow_radius = 10
```

###### `pixdecor.shadow_color`
Sets the color of the drop shadows.
Accepts an RGBA color value. The default is `0.0 0.0 0.0 0.25`.
Example:
```ini
shadow_color = 0.0 0.0 0.0 0.25
```

###### `pixdecor.inactive_shadow_color`
Sets the color of the drop shadows for unfocused windows.
Accepts an RGBA color value. The default is `0.0 0.0 0.0 0.25`.
Example:
```ini
inactive_shadow_color = 0.0 0.0 0.0 0.25
```

##### **Buttons**

###### `pixdecor.button_layout`
Sets the layout of the `minimize`, `maximize`, and `close` buttons. Use commas to separate buttons and a colon to separate buttons placed on the left from buttons placed on the right.
Accepts a button-layout string. The default is `:minimize,maximize,close`.
Example:
```ini
button_layout = :minimize,maximize,close
```

###### `pixdecor.button_color`
Sets the color of the minimize, maximize, and close buttons.
Accepts an RGBA color value. The default is `0.0 0.0 0.0 1.0`.
Example:
```ini
button_color = 1.0 1.0 1.0 1.0
```

###### `pixdecor.button_line_thickness`
Sets the thickness of the lines used to draw the minimize, maximize, and close buttons.
Accepts a number greater than or equal to **0.0**. The default is **0.7**.
Example:
```ini
button_line_thickness = 0.7
```

###### `pixdecor.left_button_spacing`
Sets the space between each button on the left.
Accepts an integer greater than or equal to **0**. The default is **5**.
Example:
```ini
left_button_spacing = 5
```

###### `pixdecor.right_button_spacing`
Sets the space between each button on the right.
Accepts an integer greater than or equal to **0**. The default is **5**.
Example:
```ini
right_button_spacing = 5
```

###### `pixdecor.left_button_x_offset`
Moves the buttons on the left horizontally.
Accepts an integer. The default is **0**.
Example:
```ini
left_button_x_offset = 0
```

###### `pixdecor.right_button_x_offset`
Moves the buttons on the right horizontally.
Accepts an integer. The default is **0**.
Example:
```ini
right_button_x_offset = 0
```

###### `pixdecor.button_y_offset`
Moves the window buttons vertically.
Accepts an integer. The default is **0**.
Example:
```ini
button_y_offset = 0
```

###### `pixdecor.button_hover_duration`
Sets the duration of the button hover animation in milliseconds.
Accepts an integer greater than or equal to **0**. The default is **500**.
Example:
```ini
button_hover_duration = 500
```

###### `pixdecor.button_minimize_image`
Sets a PNG image to use for the minimize button.
Accepts a file path. The default is empty.
Example:
```ini
button_minimize_image = /path/to/minimize.png
```

###### `pixdecor.button_maximize_image`
Sets a PNG image to use for the maximize button.
Accepts a file path. The default is empty.
Example:
```ini
button_maximize_image = /path/to/maximize.png
```

###### `pixdecor.button_restore_image`
Sets a PNG image to use for the restore button.
Accepts a file path. The default is empty.
Example:
```ini
button_restore_image = /path/to/restore.png
```

###### `pixdecor.button_close_image`
Sets a PNG image to use for the close button.
Accepts a file path. The default is empty.
Example:
```ini
button_close_image = /path/to/close.png
```

###### `pixdecor.button_minimize_hover_image`
Sets a PNG image to use when hovering over the minimize button.
Accepts a file path. The default is empty.
Example:
```ini
button_minimize_hover_image = /path/to/minimize-hover.png
```

###### `pixdecor.button_maximize_hover_image`
Sets a PNG image to use when hovering over the maximize button.
Accepts a file path. The default is empty.
Example:
```ini
button_maximize_hover_image = /path/to/maximize-hover.png
```

###### `pixdecor.button_restore_hover_image`
Sets a PNG image to use when hovering over the restore button.
Accepts a file path. The default is empty.
Example:
```ini
button_restore_hover_image = /path/to/restore-hover.png
```

###### `pixdecor.button_close_hover_image`
Sets a PNG image to use when hovering over the close button.
Accepts a file path. The default is empty.
Example:
```ini
button_close_hover_image = /path/to/close-hover.png
```

##### **Shade**

###### `pixdecor.enable_shade`
Enables the window shade effect. When enabled, the axis binding or scrolling on a Pixdecor titlebar can be used to shade a window into its titlebar.
Accepts `true` or `false`. The default is `true`.
Example:
```ini
enable_shade = true
```

###### `pixdecor.shade_duration`
Sets the duration of the shade animation in milliseconds and its animation curve.
Accepts a Wayfire animation value with a non-negative duration. The default is `1000ms sigmoid`.
Example:
```ini
shade_duration = 1000ms sigmoid
```

###### `pixdecor.shade_modifier`
Sets the modifier keys that must be held while scrolling on a titlebar to shade or unshade the window.
Accepts a key binding. The default is `<super> <ctrl>`.
Example:
```ini
shade_modifier = <super> <ctrl>
```

###### `pixdecor.shade_toggle`
Sets an activator that toggles shading for the active window.
Accepts a Wayfire activator. The default is empty, meaning no activator is assigned.
Example:
```ini
shade_toggle =
```

###### `pixdecor.csd_titlebar_height`
Sets the assumed height of a client-side decoration (CSD) titlebar. Because the client surface titlebar height cannot be determined directly, this option allows it to be adjusted manually.
Accepts an integer greater than or equal to **0**. The default is **32**.
Example:
```ini
csd_titlebar_height = 32
```