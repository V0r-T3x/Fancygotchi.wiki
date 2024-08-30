# Theme folder  
----
The theme folders needs to respect this folder tree architecture:
```
theme folder name (e.g.: cyber
├── resolutions folder (e.g.: 320x240)
│   ├── config-h.toml
│   └── config-v.toml
├── img folder
│   ├── bg folder 
│   │   ├── [background images files]
│   │   ├── [animated background gif images files]
│   │   └── [foreground images files]
│   ├── face folder 
│   │   └── [face images files]
│   ├── friend_face folder 
│   │   └── [friend face images files]
│   ├── widgets folder 
│   │   └── widget folder 
│   │       └── [widget images files]
│   └── icons folder
│       └── favicon.png
├── fonts folder
│   ├── [fonts files]
├── style.css
└── info.json
```
- Theme folder name: It is used as theme reference for the theme manager.
- Resolution folder: The manager is using the display resolution to search for the configuration file in the theme folder.  
  - config-h.toml: This is the horizontal theme configuration file (for rotation 0 or 180).
  - config-v.toml: This is the vertical theme configuration file (for rotation 90 or 270).
> Here's a non-exhaustive list of compatible displays and resolutions for Pwnagotchi:
> <p align="center"><img src="https://private-user-images.githubusercontent.com/70115207/306469500-a1197aa9-7a63-4e54-9a0e-68c849dc25f1.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MTQzMTIyNTcsIm5iZiI6MTcxNDMxMTk1NywicGF0aCI6Ii83MDExNTIwNy8zMDY0Njk1MDAtYTExOTdhYTktN2E2My00ZTU0LTlhMGUtNjhjODQ5ZGMyNWYxLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA0MjglMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwNDI4VDEzNDU1N1omWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTg1N2JlMTA4ZTg4ZmI0ZTk5OWVlM2ZlYzJjMzhjMTI2ZDUyZWMzOGExMGEyZjZlMTE4YTkyOTljYjRkODU4OWImWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.jrkBIyr2BkyDWS0gGJZFbabOMhJETl-Ykd50cQAGjJM"></img></p>
- Img folder: It contain all image used by the theme. It can contain, background, foreground, faces, icons or any customs images for the theme.
  - Icons folder: It can contain a `favicon.png` image used to customize the web browser favorite icon. It can contain custom icons for the theme.
  - Bg folder: 
  - Face folder:  
  - Friend_face folder:  
  - Widgets folder:  
        - Widget folder:  
- Fonts folder: It contain the custom fonts files for the theme.
- style.css: This css file is use to change the web UI style.
- info.json: This json file is use for the theme description. It can contain credit or any useful information about the theme configuration. Here an example of the info file:
```
{
  "author": "Author Name", 
  "version": "1.0.0", # The version of the theme
  "display": "displayhatmini", # Compatible displays with the theme
  "plugins": "memtemp.py, bt-tether.py", # List of pre-configured plugins
  "notes": "memtemp.py needs to be put in vertical mode" # Useful information about the theme
}
```

# General options
----
This start with `[theme.options]`.   
- `stealth_mode = false` (WIP): If the stealth mode is enabled, this will hide every widget with a z-axis under 100.  
- `fg_image` (WIP): Foreground image name.   
` bg_color`: Background colour. The colour can be a name colour, hexadecimal or RGBA colour tuple. 
- `bg_image`: Background image name.  
- `bg_anim_image`:  
Animated background gif name.  
- `font_sizes`: Font sizes in this order: `[Bold, BoldSmall, Medium, Huge, BoldBig, Small]`  

- Fonts options:   
  - If a file extension is provided, the font file will be sourced from inside the theme's fonts folder.
  - If there is no file extension specified, the system's default font files will be used.
  - If the configuration value is an empty bracket, the default fonts will be used.
- `font`: The UI general font.
- `font_bold`: The UI general bold font.
- `status_font`: The status font.
- `font_awesome`: The font awesome file use for UI icons.
- `label_spacing`: General label space.  
- `size_offset`: Status font offset.  
- `cursor`: Cursor symbol.
- `friend_bars`: Friend bar gauge symbol.
- `friend_no_bars`: Friend missing bar gauge symbol.
- `main_text_color = ['color1', 'color2']`: The main text colour configuration determines the colour that will be applied to all widget elements. 
  - If more than one colour is specified in the list, the text colour will cycle through the colours in the list.
- `color_mode = ['P','P']`: 
  - The first input in the list specifies the color mode for web images. 
  - The second input in the list specifies the color mode for hardware output.
  - It accepts PIL colour mode values:
    1. `1`: 1-bit pixels, black and white, stored with one pixel per byte.
    2. `L`: 8-bit pixels, grayscale.
    3. `P`: 8-bit pixels, mapped to any other mode using a color palette.
    4. `RGB`: 3x8-bit pixels, true color.
    5. `RGBA`: 4x8-bit pixels, true color with transparency mask.
    6. `CMYK`: 4x8-bit pixels, color separation.
    7. `YCbCr`: 3x8-bit pixels, color video format.
    8. `LAB`: 3x8-bit pixels, L*a*b color space.
    9. `HSV`: 3x8-bit pixels, Hue, Saturation, Value color space.
    10. `I`: 32-bit signed integer pixels.
    11. `F`: 32-bit floating-point pixels.

# Development options
----
This start with `[theme.dev]`.    
- `refresh`: Specifies the frequency at which animated background frame the theme will refresh.
  - `-1`: The theme refresh is turned off.
  - `0` or positive integer: The theme will refresh every specified number of frames.

- `log`: Determines whether prompt logging is enabled.
  - `true`: Prompt logging is enabled.
  - `false`: Prompt logging is disabled.

- `debug`: Determines if the messages log are shown in the regular log or only in debug mode.
  - `true`: Debug mode is enabled, log only appear in the debug log.
  - `false`: Warning mode is enabled, log is appearing in the regular log as warnings.

# Widget options:  
----
This start with `[theme.widgets]`. If there is no custom widgets options, Fancygotchi will use the default value front the pwnagotchi UI and allocate defaults value for custom options.  

## General widget options
Every widget can have those basic options.
- `position = []`:  
  - [x,y] for Text, LabeledValue and bitmap.  
  - [x,y,x1,y1] for Line, rect and filledrect.  
- `color = []`: The color configuration determines the colour that will be applied to this widget elements. 
  - If more than one colour is specified in the list, the text colour will cycle through the colours in the list.
- `z_axis`: This option is used to sort widget on the canvas, and to define which widget will be visible in stealth mode (over 100).

## Text & LabeledValue  
- `text_font`: A custom font can be use for this specific widget.
- `text_font_size`: A custom font size can be use for this specific widget.
- `size_offset`: A custom font offset can be use for this specific widget.
- `icon`: `true` or `false`
  - for `Text`: It will can be used to enable the custom `face` image, the custom `friend_face` image (WIP) or a random custom `aps` image (WIP).
  - for `LabaledValue`: It will be use to enable the custom label icon (for images or font awesome icons). The `label` will be used as reference for the custom icon source.
- `icon_color`: If it is enabled, the icon will be tinted with the `color`.
- `mask`: If it is enabled, the visible layer of the image will become a one colour mask.
- `refine`: The factor used for zoom and mask cut.
- `zoom`: The factor used to resize the icon image.
  - `1`: The image stay at the same size.
  - `under 1`: The image is smaller.
  - `over 1`: The image is bigger.
- `image_type`: The image extension use. By default it is `png`.
### Text
- `wrap`: If the text need to wrap or will be cut.
- `max_length`: Define the text length of the widget.
### LabeledValue  
- `label`: This option is used to customize the label. It can be a text, an `icon` path, or a `font_awesome` symbol code.
- `label_font`: A custom font can be use for this specific widget label.
- `label_font_size`: A custom font size can be use for this specific widget label.
- `label_spacing`: Spacing between the label and the text of this specific widget. The value can be negative.
- `label_line_spacing`: Vertical spacing between the label and the text of this specific widget. The value can be negative.
- `f_awesome`: If it is enabled, the label will use font_awesome. The symbol code is contained into the `label` value.
- `f_awesome_size`: A custom font awesome size can be use for this specific widget label.

## Line
- `width`: The line width.  

## Bitmap
- `path`: The relative file path from the img folder.  

## rect  
Rect has no special options.  

## filledrect  
Filletrect has no special options.  

