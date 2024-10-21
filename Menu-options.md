# Menu options
----

(FancyServer & FancyMenu & FancyTools)  

The Menu is managed by three system.  
FancyTools is adding a new set of commands to the terminal console.  
FancyServer is relaying the commands from the terminal to Fancygotchi.  
FancyMenu is the menu system for the pwnagotchi hardware display.  

# FancyServer

**FancyServer** is a core component of the FancyGotchi ecosystem, designed to link **FancyTools** with the rest of the system, including the **FancyMenu** and **FancyDisplay** components. It acts as a server that listens for commands and processes actions such as managing plugins, controlling the menu, and handling system commands like shutdown or reboot.

## How FancyServer Works

The **FancyServer** runs as a singleton, ensuring only one instance is ever active. It leverages Python’s `asyncio` and `threading` libraries to run an asynchronous event loop in a background thread. This allows it to handle multiple commands concurrently without blocking other processes in the system.

## How to enable it

It can be enabled in the `/etc/pwnagotchi/config.toml` file with the option `main.plugins.Fancygotchi.fancyserver = True`, or by enabling it inside the webUI page with the theme selector.

# FancyTools

FancyTools is a command-line tool to manage FancyGotchi settings, plugins, themes, screens, and system commands.

## Command Usage

### General Options

- `-d`, `--diagnostic [args]`  
  **Usage**: `fancytools -d`  
  **Description**: Generates a full anonymized system report. Additional arguments can be added for more detailed reports. Logs are stored in `/var/log/fancytools/`. The directory is created automatically if it doesn't exist.

- `-p`, `--plugin <plugin>`  
  **Usage**: `fancytools -p <plugin>`  
  **Description**: Toggles the specified plugin. Use `--enable` to activate the plugin.

- `-e`, `--enable`  
  **Usage**: `fancytools -p <plugin> --enable`  
  **Description**: Enables the specified plugin. By default, plugins are disabled.

- `-r`, `--restart [mode]`  
  **Usage**: `fancytools -r [auto|manu]`  
  **Description**: Restarts the system in automatic or manual mode. Defaults to normal if not specified.

- `-b`, `--reboot [mode]`  
  **Usage**: `fancytools -b [auto|manu]`  
  **Description**: Reboots the system. Defaults to normal if no mode is specified.

- `-s`, `--shutdown`  
  **Usage**: `fancytools -s`  
  **Description**: Shuts down the system.

### Menu Controls

- `-m`, `--menu <toggle|up|down|left|right|select>`  
  **Usage**: `fancytools -m toggle`  
  **Description**: Controls the menu navigation using specified actions.

### Plugin Management

- `-pr`, `--refresh-plugins`  
  **Usage**: `fancytools -pr`  
  **Description**: Refreshes the list of installed plugins.

### Theme Management

- `-ts`, `--theme-select <name> <rotation>`  
  **Usage**: `fancytools -ts <theme> <rotation>`  
  **Description**: Selects a theme by name and sets screen rotation (0, 90, 180, or 270 degrees).

- `-tr`, `--theme-refresh`  
  **Usage**: `fancytools -tr`  
  **Description**: Refreshes the currently active theme.

### Screen Management

- `-S`, `--stealth-mode`  
  **Usage**: `fancytools -S`  
  **Description**: Toggles stealth mode.

- `-sw`, `--switch-screen-mode <next|previous>`  
  **Usage**: `fancytools -sw next`  
  **Description**: Switches between different screen modes.

- `-s2`, `--second-screen <enable|disable>`  
  **Usage**: `fancytools -s2 enable`  
  **Description**: Enables or disables the second screen.

- `-sc`, `--screen-saver <next|previous>`  
  **Usage**: `fancytools -sc next`  
  **Description**: Switches between different screen savers.

### Script Execution

- `-rb`, `--run-bash <script-path>`  
  **Usage**: `fancytools -rb /path/to/script.sh`  
  **Description**: Runs the specified bash script.

- `-rp`, `--run-python <file>`  
  **Usage**: `fancytools -rp /path/to/script.py`  
  **Description**: Runs the specified Python script.

# FancyMenu

## Menu Theme Options

The `menu_theme` dictionary can include the following options:

- `width`: Width of the menu (default: 100)
- `height`: Height of the menu (default: '100%')
- `position`: [x, y] coordinates for menu placement
- `bg_color`: Background color of the menu (default: transparent)
- `bg_image`: Path to background image file
- `bg_mode`: Mode for rendering background image (default: 'normal')
- `border_color`: Color of the menu border (default: 'black')
- `timeout`: Time in seconds before menu auto-closes (0 for no timeout)
- `motion_text`: Enable scrolling text for long items (default: True)
- `motion_text_speed`: Speed of scrolling text (default: 20)

### Title Options
- `title_font_size`: Font size for the menu title (default: 'Medium')
- `title_color`: Color of the title text (default: 'black')
- `title_position`: [x, y] coordinates for title placement

### Button Options
- `button_height`: Height of each button (default: 15)
- `buttons_width`: Width of the button area (default: '90%')
- `buttons_height`: Height of the button area (default: '90%')
- `button_spacing`: Space between buttons (default: 5)
- `buttons_position`: [x, y] coordinates for button area placement
- `button_font_size`: Font size for button text (default: 'Medium')
- `button_bg_color`: Background color of normal buttons
- `button_text_color`: Text color of normal buttons (default: 'black')
- `button_bg_image`: Path to background image for normal buttons
- `highlight_color`: Background color of selected button (default: 'black')
- `highlight_text_color`: Text color of selected button (default: 'white')
- `highlight_button_bg_image`: Path to background image for selected button

## Custom Menus

Custom menus can be defined in the `custom_menus` dictionary. Each menu is a dictionary with the following structure:
```
# Custom menu structure example:
[theme.menu.menu1.options]
title = "My Custom menu"
back = ""

[theme.menu.menu1.btn1]
title = "Enable bt-ether"
action = "plugin"
name = "bt-tether"
enable = true

[theme.menu.menu1.btn2]
title = "Run script1.sh"
action = "run_bash"
file = "script1.sh"

[theme.menu.menu1.btn3]
title = "Run file_writer.py"
action = "run_python"
file = "file_writer.py"
```

- `options`: Defines menu-specific options
- `btn1`, `btn2`, etc.: Define buttons in the menu
- `action`: Specifies the type of action (e.g., "submenu", "plugin", "theme_select")
- `command`: The command to execute when the button is selected

## Built-in Menus

The FancyMenu system automatically populates menus for plugins and themes:

- Plugins menu: Allows enabling/disabling plugins
- Themes menu: Allows selecting themes and rotations

## Navigation

- Use 'up' and 'down' to navigate menu items
- Use 'left' to go back to the parent menu
- Use 'right' to enter a submenu

This configuration system allows for highly customizable menus in your Fancygotchi interface. Adjust the options to fit your specific needs and design preferences.

## Main menu
- The main menu have three submenu, the plugins, Fancygotchi and System.
<p align="center"><img alt="webUI" src="https://github.com/user-attachments/assets/b7884459-31d5-41db-8bd2-c92572ff4f94" width="400px"></p>

## Plugins menu
- The plugins menu have two submenu.
  - The theme refresh is to load the new installed plugins.
  - The theme toggle submenu.
<p align="center"><img alt="webUI" src="https://github.com/user-attachments/assets/d21391e2-4667-440a-82bb-8b81b45f1e7f" width="400px"></p>

## Plugins toggle menu
- The plugins toggle contain the list of every installed plugins.
<p align="center"><img alt="webUI" src="https://github.com/user-attachments/assets/3d0a5a13-0872-4d53-bce4-ed7fcf487af4" width="400px"></p>

## Submenu plugins toggle menu
- The plugins toggle submenu have two button, to enable and disable the selected plugin.
<p align="center"><img alt="webUI" src="https://github.com/user-attachments/assets/3b5acc95-37e9-41b5-b788-c35bb1aa7358" width="400px"></p>

## Fancygotchi menu
- Fancygotchi submenu contain 
<p align="center"><img alt="webUI" src="https://github.com/user-attachments/assets/9dd1ff50-ade8-4ba7-9099-6f9cf4aab65f" width="400px"></p>

## Theme selector
<p align="center"><img alt="webUI" src="https://github.com/user-attachments/assets/5d983887-c391-4865-a70e-255b70652624" width="400px"></p>

## Submenu theme selector
<p align="center"><img alt="webUI" src="https://github.com/user-attachments/assets/a0de9b54-2d28-4a58-bd2f-906292b786ee" width="400px"></p>

## System menu
<p align="center"><img alt="webUI" src="https://github.com/user-attachments/assets/300b11d2-f90a-4dc6-8f62-6603990967f3" width="400px"></p>

## Custom menu...
<p align="center"><img alt="webUI" src="https://github.com/user-attachments/assets/6e9ce327-830a-42eb-8d7e-f1e8122912c2" width="400px"></p>








<p align="center"><img alt="webUI" src="" width="400px"></p>