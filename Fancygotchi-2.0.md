# First steps  
----
## Configuration  
```
ui.fps = 1 #<-- need to have an higher value than 0.0

ui.display.enabled = true #<-- need to be true for Fancygotchi even in headless mode
ui.display.rotation = 0
ui.display.type = "displayhatmini" #<-- select your display (this will select the resolution type if in headless mode)

main.plugins.Fancygotchi.enabled = true #<-- Fancygotchi will generate a default config 
main.plugins.Fancygotchi.rotation = 0 # 0 or 180 is horizontal mode, 90 or 270 is vertival mode
main.plugins.Fancygotchi.theme = "" #<-- if empty the default theme will be loaded

fs.memory.mounts.data.enabled = true
fs.memory.mounts.data.mount = "/var/tmp/pwnagotchi"
fs.memory.mounts.data.size = "50M" #<-- need to be set at 50M, else this can cause a errno 30 and the tmp file become read only and the pwnagotchi can't save his data
fs.memory.mounts.data.sync = 3600
fs.memory.mounts.data.zram = true
fs.memory.mounts.data.rsync = true
```

# The web UI  
----
## Theme manager
- Theme selector
    - Theme
    - Rotation
    - Delete
- Theme uploader
    - Upload theme zip file
- Theme description

# Theme configuration  
----
- Features  
✅ hack the core, verify the hack every load, restart one time after hack  
    ✅ auto-update protection  
✅ hack view file to export image  
✅ hack state.py file to consult any widget attributes  
✅ Protect the RSA key  
  
✅ Animated background  
✅ css link - icon change *  
✅ linking new config file  
✅ jumping between theme  
✅ linking icon feature  
✅ Stealth mode  
✅ horizontal/vertical mode with rotation  
✅ adding background color with alpha channel  
✅ adding the animated background   
✅ adding a foreground  
✅ adding a list of color to make components flashing  
✅ adding a label_line_spacing to adjust it vertical position  
✅ (face map)all images faces are loaded into the faces GLOBAL, instead of loading each time from the from the SD card  
✅ Zoom feature to make icons or images bigger or smaller  
✅ Mask creation for image before conversion into 1bit  
✅ Using resolution instead of display name in the theme folder tree  
✅ Trigger the fancy_change when any other plugin is enabled  
✅ Adding wrap option on any components.  
✅ Colorize icons images independently  
✅ Root path fix  
✅ Main color text cycle  
✅ embedded default theme  
✅ no need css or img  
✅ if not configured,default theme is loaded  
✅ web UI theme and orientation selector  
✅ the theme folder is automatically created when Fancygotchi web UI is loaded.  
✅ Theme uploader and theme list refresh  
✅ Theme delete button  
✅ Theme description  