Welcome to the Pixdecor wiki!

# Pixdecor

Pixdecor is a highly configurable window decoration plugin for Wayfire.

Defined in:

- `metadata/pixdecor.xml`

## Configuration

Pixdecor options are configured in the `[pixdecor]` section of `wayfire.ini`:

```ini
[pixdecor]
option = value
```

Options accept different types of values depending on what they control. These include integers, colors, strings, booleans, and Wayfire criteria expressions.

For example:

```ini
border_size = 2
maximized_borders = true
fg_color = 0.25 0.26 0.28 1.0
ignore_views = (app_id contains "thunar" | app_id contains "firefox")
```

## Criteria

Criteria match windows based on their properties.

| Property | Accepted criteria |
| --- | --- |
| Title | `title [is\|contains] "<string>"` |
| App ID | `app_id [is\|contains] "<string>"` |
| Type | `type is ["toplevel"\|"x-or"\|"unmanaged"\|"background"\|"panel"\|"overlay"\|"unknown"]` |
| Focusable | `focusable is [true\|false]` |
| Role | `role is ["TOPLEVEL"\|"UNMANAGED"\|"DESKTOP_ENVIRONMENT"]` |
| Fullscreen | `fullscreen is [true\|false]` |
| Activated | `activated is [true\|false]` |
| Minimized | `minimized is [true\|false]` |
| Maximized | `maximized is [true\|false]` |
| Floating | `floating is [true\|false]` |
| Tiled left | `tiled-left is [true\|false]` |
| Tiled right | `tiled-right is [true\|false]` |
| Tiled top | `tiled-top is [true\|false]` |
| Tiled bottom | `tiled-bottom is [true\|false]` |

Criteria can be combined using parentheses `(...)` and the following logical operators:

| Operator | Meaning |
| --- | --- |
| `!` | NOT |
| `&` | AND |
| `\|` | OR |
 
There is no operator precedence, so parentheses are required when combining more complex expressions.
```text
((critA & critB) & critC)
```

The special values `all` and `none` can also be used:
- `all` always evaluates to `true`
- `none` always evaluates to `false`


## Options

### **Borders**

`pixdecor.border_size`  
Sets the border size in pixels  
Accepts an integer greater than or equal to **0**  
The default is **5**  

`pixdecor.maximized_borders`  
Controls whether side and bottom decorations are rendered on maximized windows  
Accepts `true` or `false`. The default is `false`  

`pixdecor.fg_color`  
Sets the window border color when the window has focus  
Accepts an RGBA color value. The default is `0.9 0.65 0.04 1.0`  

`pixdecor.bg_color`  
Sets the window border color when the window does not have focus  
Accepts an RGBA color value. The default is `0.07 0.27 0.5 0.85`  

### **Window Matching**

`pixdecor.ignore_views`  
Disables window decoration for windows matching the specified criteria  
Accepts a Wayfire criteria expression. The default is `none`  

`pixdecor.always_decorate`  
Forces window decoration for windows matching the specified criteria  
Accepts a Wayfire criteria expression. The default is `none`  

### **Titlebar**

`pixdecor.titlebar`  
Controls when a titlebar with title text and window buttons is rendered  
The default is `always`  
Possible values: `always` `windowed` `maximized` `never`  

`pixdecor.title_font`  
Sets the font used for the titlebar. The font size determines the titlebar height  
Accepts a font description string. The default is `sans 12`  

`pixdecor.fg_text_color`  
Sets the titlebar text color when the window has focus  
Accepts an RGBA color value. The default is `1.0 1.0 1.0 1.0`  

`pixdecor.bg_text_color`  
Sets the titlebar text color when the window does not have focus  
Accepts an RGBA color value. The default is `0.7 0.7 0.7 1.0`  

`pixdecor.title_text_align`  
Sets the alignment of the titlebar text  
Possible values are `0` for left, `1` for center, and `2` for right. The default is **1** (`Center`)  

`pixdecor.csd_titlebar_height`  
Sets the assumed height of a client-side decoration (CSD) titlebar. Because the client surface titlebar height cannot be determined directly, this option allows it to be adjusted manually  
Accepts an integer greater than or equal to **0**. The default is **32**  

### **Effects**

`pixdecor.overlay_engine`  
Sets the overlay engine  
Possible values are `none`, `rounded_corners`, and `beveled_glass`. The default is `none`  

`pixdecor.effect_type`  
Sets the titlebar background effect  
Possible values are `none`, `smoke`, `ink`, `clouds`, `halftone`, `pattern`, `lava`, `hex`, `zebra`, `neural_network`, `hexagon_maze`, `raymarched_truchet`, `neon_pattern`, `neon_rings`, and `deco`. The default is `none`  

`pixdecor.effect_color`  
Sets the color of the titlebar background effect  
Accepts an RGBA color value. The default is `0.88 0.11 0.14 1.0`  

`pixdecor.animate`  
Enables animation and constant repainting of window-decoration effects. Enabling this option can use significant system resources  
Accepts `true` or `false`. The default is `false`  

`pixdecor.rounded_corner_radius`  
Sets the radius used for rounded corners  
Accepts an integer greater than or equal to **0**. The default is **5**  

### **Shadows**

`pixdecor.maximized_shadows`  
Controls whether space is allocated for shadows on maximized windows  
Accepts `true` or `false`. The default is `false`  

`pixdecor.shadow_radius`  
Sets the radius used for window shadows  
Accepts an integer greater than or equal to **0**. The default is **10**  

`pixdecor.shadow_color`  
Sets the color of the drop shadows  
Accepts an RGBA color value. The default is `0.0 0.0 0.0 0.25`  

`pixdecor.inactive_shadow_color`  
Sets the color of the drop shadows for unfocused windows  
Accepts an RGBA color value. The default is `0.0 0.0 0.0 0.25`  

### **Buttons**

`pixdecor.button_layout`  
Sets the layout of the `minimize`, `maximize`, and `close` buttons. Use commas to separate buttons and a colon to separate buttons placed on the left from buttons placed on the right  
Accepts a button-layout string. The default is `:minimize,maximize,close`  

`pixdecor.button_color`  
Sets the color of the minimize, maximize, and close buttons  
Accepts an RGBA color value. The default is `0.0 0.0 0.0 1.0`  

`pixdecor.button_line_thickness`  
Sets the thickness of the lines used to draw the minimize, maximize, and close buttons  
Accepts a number greater than or equal to **0.0**. The default is **0.7**  

`pixdecor.left_button_spacing`  
Sets the space between each button on the left  
Accepts an integer greater than or equal to **0**. The default is **5**  

`pixdecor.right_button_spacing`  
Sets the space between each button on the right  
Accepts an integer greater than or equal to **0**. The default is **5**  

`pixdecor.left_button_x_offset`  
Moves the buttons on the left horizontally  
Accepts an integer. The default is **0**  

`pixdecor.right_button_x_offset`  
Moves the buttons on the right horizontally  
Accepts an integer. The default is **0**  

`pixdecor.button_y_offset`  
Moves the window buttons vertically  
Accepts an integer. The default is **0**  

`pixdecor.button_hover_duration`  
Sets the duration of the button hover animation in milliseconds  
Accepts an integer greater than or equal to **0**. The default is **500**  

`pixdecor.button_minimize_image`  
Sets a PNG image to use for the minimize button  
Accepts a file path. The default is empty  

`pixdecor.button_maximize_image`  
Sets a PNG image to use for the maximize button  
Accepts a file path. The default is empty  

`pixdecor.button_restore_image`  
Sets a PNG image to use for the restore button  
Accepts a file path. The default is empty  

`pixdecor.button_close_image`  
Sets a PNG image to use for the close button  
Accepts a file path. The default is empty  

`pixdecor.button_minimize_hover_image`  
Sets a PNG image to use when hovering over the minimize button  
Accepts a file path. The default is empty  

`pixdecor.button_maximize_hover_image`  
Sets a PNG image to use when hovering over the maximize button  
Accepts a file path. The default is empty  

`pixdecor.button_restore_hover_image`  
Sets a PNG image to use when hovering over the restore button  
Accepts a file path. The default is empty  

`pixdecor.button_close_hover_image`  
Sets a PNG image to use when hovering over the close button  
Accepts a file path. The default is empty  

### **Shade**

`pixdecor.enable_shade`  
Enables the window shade effect. When enabled, the axis binding or scrolling on a Pixdecor titlebar can be used to shade a window into its titlebar  
Accepts `true` or `false`. The default is `true`  

`pixdecor.shade_duration`  
Sets the duration of the shade animation in milliseconds and its animation curve  
Accepts a Wayfire animation value with a non-negative duration. The default is `1000ms sigmoid`  

`pixdecor.shade_modifier`  
Sets the modifier keys that must be held while scrolling on a titlebar to shade or unshade the window  
Accepts a key binding. The default is `<super> <ctrl>`  

`pixdecor.shade_toggle`  
Sets an activator that toggles shading for the active window  
Accepts a Wayfire activator. The default is empty, meaning no activator is assigned  
