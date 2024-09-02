# Submenu (1.)  
----
Fancygotchi web user interface is divided into different pages accessible with the submenu.  
- Theme Manager: Navigate to the Theme Manager page to select your Pwnagotchi's appearance.  
- Configuration: This section is actually a work in progress. The Configuration page will give you a way to adjust settings and preferences for your Fancygotchi theme.  

- Theme Editor: This section is not actually available. but this will be a visual Theme Editor page to create or modify themes for your Pwnagotchi.  
<p align="center"><img alt="webUI" src="https://github.com/user-attachments/assets/6027fc16-3745-4ef5-bf38-4e3029667d48" width="600px"></p>

# Theme manager  
----
The first section is the Theme manager section. 

## Theme selector (2.)  
- Theme: Choose from available themes. The default and active themes cannot be deleted.  
- Adjust the rotation settings for selected themes.  
  - Horizontal Mode: 0 or 180 degrees  
  - Vertical Mode: 90 or 270 degrees 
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

# Theme configuration (WIP)  
----
# Theme editor (N/A)
----
coming soon