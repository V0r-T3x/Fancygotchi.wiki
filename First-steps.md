# Configuration  
----
- You need to configure your display, and for a better result set an higher fps.
```
ui.fps = 1 #<-- need to have an higher value than 0.0

ui.display.enabled = true #<-- Can be use at false for an headless mode
ui.display.rotation = 0
ui.display.type = "displayhatmini" #<-- select your display (this will select the resolution type if in headless mode)
```

# Install steps
## Online
- Download the last Fancygotchi version with the terminal (Change the path for you custom plugins folder, the default one is generally `/usr/local/share/pwnagotchi/custom-plugins/`):  
```
curl -o /usr/local/share/pwnagotchi/custom-plugins/Fancygotchi.py -JL https://raw.githubusercontent.com/V0r-T3x/Fancygotchi/main/Fancygotchi.py
```

## Offline

- Use an ftp or scp client to connect to the 10.0.0.2.

- Save Fancygotchi.py into the `/home/pi`.

- Transfer the file into the custom plugins folder:
```
cp /home/pi/Fancygotchi.py /usr/local/share/pwnagotchi/custom-plugins/Fancygotchi.py
```

## Enabling

- The pwnagotchi need to be restarted to load the plugin.
```
sudo service pwnagotchi restart
```
- Go to the pwnagotchi web UI to enable the plugin. At the first load, the pwnagotchi will restart and the default theme will be loaded.

- Congratulation, Fancygotchi is now installed. 


***

## Alternative install
- Add Fancygotchi inside the `/etc/pwnagotchi/config.toml` custom plugins repo list:
```
main.custom_plugin_repos = [
 "..."
 "https://github.com/V0r-T3x/Fancygotchi/archive/master.zip",
]
```
- Update the plugins list in the terminal:
```
sudo pwnagotchi plugins update
```
- You can list the plugins with:
```
sudo pwnagotchi plugins list
```
- You can install Fancygotchi with:
```
sudo pwnagotchi plugins install Fancygotchi
```