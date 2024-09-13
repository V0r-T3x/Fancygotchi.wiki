# Submenu (1.)  
----
Fancygotchi web user interface is divided into different pages accessible with the submenu.  
- Theme Manager: Navigate to the Theme Manager page to select your Pwnagotchi's appearance.  
- Configuration: This section is actually a work in progress. The Configuration page will give you a way to adjust settings and preferences for your Fancygotchi theme.  

- Theme Editor: This section is not actually available. but this will be a visual Theme Editor page to create or modify themes for your Pwnagotchi.  
<p align="center"><img alt="webUI" src="https://github.com/user-attachments/assets/46bc14f8-fb39-47f3-b2cc-04236412f9ff" width="600px"></p>

# Theme manager  
----
The first section is the Theme manager section. 

## Theme selector (2.)  
- Theme: Choose from available themes. The default and active themes cannot be deleted.  
- Adjust the rotation settings for selected themes.  
  - Horizontal Mode: 0 or 180 degrees  
  - Vertical Mode: 90 or 270 degrees
- Select theme: The button will apply the selected theme.  
- Copy theme: The button will copy the selected theme folder.  
- Rename theme: the button will open a pop-up to ask for the new name for the selected theme.  
- Delete theme: the button will delete the selected theme.  
- Theme export: the selected theme folder can be exported into a zip format, this file can be used with the uploader. 
## Theme description (3.)  
- Interactive description that updates based on the selected theme.  
## Theme uploader (4.)  
- Upload Theme Zip File: Upload a new theme in ZIP format for installation.   
```
zip file
└── theme folder name (e.g.: cyber)
    ├── config folder
    │   ├── [config-h.toml] or [config.toml]
    │   ├── [config-v.toml]
    │   └── resolutions folder (e.g.: 320x240)
    │       ├── [config-h.toml]
    │       └── [config-v.toml]
    ├── img folder
    │   ├── bg folder 
    │   │   ├── [background images files]
    │   │   ├── [animated background gif images files]
    │   │   └── [foreground images files]
    │   ├── boot folder
    │   │   └── [boot animation images file]
    │   ├── face folder 
    │   │   └── [face images files]
    │   ├── friend_face folder 
    │   │   └── [friend face images files]
    │   ├── widgets folder 
    │   │   └── widget folder (e.g.: bluetooth)   
    │   │       └── [widget images files]
    │   └── icons folder
    │       └── [favicon.png]
    ├── fonts folder
    │   └── [fonts files]
    ├── [style.css]
    └── [info.json]
```
## Create New Theme (5.)
- The theme creator will create a basic default theme will all the active widget. You can choose two options for the config system:
  - The Resolution system: This will save the config file inside a resolution folder e.g: `/themes/theme_name/config/230x240/config.toml`.
  - The Orientation system: This will create two configuration file for both orientation, vertical and horizontal (config-h.toml or config-v.toml).
  - If no option is selected, the configuration file will be at the configuration folder root `/themes/theme_name/config/`.

# Theme configuration (WIP)  
----
<p align="center"><img alt="webUI" src="https://github.com/user-attachments/assets/6584e89d-f53c-41d1-b7f9-ce360ed757d3" width="600px"></p>

## Save button (6.)
- This button will save the theme configuration (config.toml, config-h.toml or config-v.toml), the style.css and the info.json.

## Configuration path (7.)
- This is the active configuration path for the configuration file.

## Theme options configuration (8.)
- This section contain all the general theme options. They can't be deleted. 

## Widget options (9.)
- This section contain all the widget options. They have a delete button to remove them.

<p align="center"><img alt="webUI" src="https://github.com/user-attachments/assets/c061c20f-41b9-4513-9bfa-b19f04d46aed" width="600px"></p>

## Add widget option button (10.)
- This button is used to add a new widget option field. The key is the reference for the theme dictionary and there is another entry to add the related value (11.).

## CSS path (12.)
- This is the theme CSS used by the web UI. 

## CSS editor (13.)
- This is the editor to edit the theme CSS used by the web UI.

## Info path (14.)
- This file is used by Fancygotchi web UI theme manager to prompt info about the selected theme.

## Info editor (15.)
- This is the editor to edit the info.json file used by Fancygotchi web UI theme manager to prompt info about the selected theme.

# Theme editor (N/A)
----
coming soon