Pixdecor is a highly configurable window decoration plugin for Wayfire.

Defined in:
- `metadata/pixdecor.xml`

## Configuration

Pixdecor options are configured in the `[pixdecor]` section of `wayfire.ini`:
```ini
[pixdecor]
option = value
```
Values can be integers, strings, booleans, or criteria expressions.

## Criteria
Criteria match windows based on their properties.
```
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

These basic criteria can be combined arbitrarily with parenthesis `(...)` and logical operators `!`, `&`, `|`.  
Note: that to chain three criteria together with a logical and, you need parenthesis because there is no order of the operators (so it will be `((critA & critB) & critC)`).  
In addition, there are the special values `all` and `none`, which are always evaluated to `true` and `false` respectively.


## Options

### **Borders**

`border_size`  
Sets the border size in pixels  
Accepts an integer greater than or equal to **0**  
The default is **5**  

`maximized_borders`  
Controls whether side and bottom decorations are rendered on maximized windows  
Accepts `true` or `false`. The default is `false`  

`fg_color`  
Sets the window border color when the window has focus  
Accepts an RGBA color value. The default is `0.9 0.65 0.04 1.0`  

`bg_color`  
Sets the window border color when the window does not have focus  
Accepts an RGBA color value. The default is `0.07 0.27 0.5 0.85`  

### **Window Matching**

`ignore_views`  
Disables window decoration for windows matching the specified criteria  
Accepts a Wayfire criteria expression. The default is `none`  
Example: ignore_views = (app_id contains "thunar" | app_id contains "firefox" | app_id is "alacritty")

`always_decorate`  
Forces window decoration for windows matching the specified criteria  
Accepts a Wayfire criteria expression. The default is `none`  
Example: always_decorate = (title contains "pavucontrol")

### **Titlebar**

`titlebar`  
Controls when a titlebar with title text and window buttons is rendered  
The default is `always`  
Possible values: `always` `windowed` `maximized` `never`  

`title_font`  
Sets the font used for the titlebar. The font size determines the titlebar height  
Accepts a font description string. The default is `sans 12`  

`fg_text_color`  
Sets the titlebar text color when the window has focus  
Accepts an RGBA color value. The default is `1.0 1.0 1.0 1.0`  

`bg_text_color`  
Sets the titlebar text color when the window does not have focus  
Accepts an RGBA color value. The default is `0.7 0.7 0.7 1.0`  

`title_text_align`  
Sets the alignment of the titlebar text  
Possible values are `0` for left, `1` for center, and `2` for right. The default is **1** (`Center`)  

`csd_titlebar_height`  
Sets the assumed height of a client-side decoration (CSD) titlebar. Because the client surface titlebar height cannot be determined directly, this option allows it to be adjusted manually  
Accepts an integer greater than or equal to **0**. The default is **32**  

### **Effects**

`overlay_engine`  
Sets the overlay engine  
Possible values are `none`, `rounded_corners`, and `beveled_glass`. The default is `none`  

`effect_type`  
Sets the titlebar background effect  
Possible values are `none`, `smoke`, `ink`, `clouds`, `halftone`, `pattern`, `lava`, `hex`, `zebra`, `neural_network`, `hexagon_maze`, `raymarched_truchet`, `neon_pattern`, `neon_rings`, and `deco`. The default is `none`  

`effect_color`  
Sets the color of the titlebar background effect  
Accepts an RGBA color value. The default is `0.88 0.11 0.14 1.0`  

`animate`  
Enables animation and constant repainting of window-decoration effects. Enabling this option can use significant system resources  
Accepts `true` or `false`. The default is `false`  

`rounded_corner_radius`  
Sets the radius used for rounded corners  
Accepts an integer greater than or equal to **0**. The default is **5**  

### **Shadows**

`maximized_shadows`  
Controls whether space is allocated for shadows on maximized windows  
Accepts `true` or `false`. The default is `false`  

`shadow_radius`  
Sets the radius used for window shadows  
Accepts an integer greater than or equal to **0**. The default is **10**  

`shadow_color`  
Sets the color of the drop shadows  
Accepts an RGBA color value. The default is `0.0 0.0 0.0 0.25`  

`inactive_shadow_color`  
Sets the color of the drop shadows for unfocused windows  
Accepts an RGBA color value. The default is `0.0 0.0 0.0 0.25`  

### **Buttons**

`button_layout`  
Sets the layout of the `minimize`, `maximize`, `close` and `icon` buttons. Use commas to separate buttons and a colon to separate buttons placed on the left from buttons placed on the right.  
Accepts a button-layout string. The default is `:minimize,maximize,close`
To include the app icon on left side of titlebar for example use `icon:minimize,maximize,close`

`button_color`  
Sets the color of the minimize, maximize, and close buttons  
Accepts an RGBA color value. The default is `0.0 0.0 0.0 1.0`  

`button_line_thickness`  
Sets the thickness of the lines used to draw the minimize, maximize, and close buttons  
Accepts a number greater than or equal to **0.0**. The default is **0.7**  

`left_button_spacing`  
Sets the space between each button on the left  
Accepts an integer greater than or equal to **0**. The default is **5**  

`right_button_spacing`  
Sets the space between each button on the right  
Accepts an integer greater than or equal to **0**. The default is **5**  

`left_button_x_offset`  
Moves the buttons on the left horizontally  
Accepts an integer. The default is **0**  

`right_button_x_offset`  
Moves the buttons on the right horizontally  
Accepts an integer. The default is **0**  

`button_y_offset`  
Moves the window buttons vertically  
Accepts an integer. The default is **0**  

`button_hover_duration`  
Sets the duration of the button hover animation in milliseconds  
Accepts an integer greater than or equal to **0**. The default is **500**  

`button_minimize_image`  
Sets a PNG image to use for the minimize button  
Accepts a file path. The default is empty  

`button_maximize_image`  
Sets a PNG image to use for the maximize button  
Accepts a file path. The default is empty  

`button_restore_image`  
Sets a PNG image to use for the restore button  
Accepts a file path. The default is empty  

`button_close_image`  
Sets a PNG image to use for the close button  
Accepts a file path. The default is empty  

`button_minimize_hover_image`  
Sets a PNG image to use when hovering over the minimize button  
Accepts a file path. The default is empty  

`button_maximize_hover_image`  
Sets a PNG image to use when hovering over the maximize button  
Accepts a file path. The default is empty  

`button_restore_hover_image`  
Sets a PNG image to use when hovering over the restore button  
Accepts a file path. The default is empty  

`button_close_hover_image`  
Sets a PNG image to use when hovering over the close button  
Accepts a file path. The default is empty  

### **Shade**

`enable_shade`  
Enables the window shade effect. When enabled, the axis binding or scrolling on a Pixdecor titlebar can be used to shade a window into its titlebar  
Accepts `true` or `false`. The default is `true`  

`shade_duration`  
Sets the duration of the shade animation in milliseconds and its animation curve  
Accepts a Wayfire animation value with a non-negative duration. The default is `1000ms sigmoid`  

`shade_modifier`  
Sets the modifier keys that must be held while scrolling on a titlebar to shade or unshade the window  
Accepts a key binding. The default is `<super> <ctrl>`  

`shade_toggle`  
Sets an activator that toggles shading for the active window  
Accepts a Wayfire activator. The default is empty, meaning no activator is assigned  
