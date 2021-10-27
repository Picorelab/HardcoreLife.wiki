All the configurations of the plugin can be located at `plugins/hardcorelife` (folder)

Structure

```
Hardcorelife/ 📁
├── config.yml 🔧
├── lives.yml ❤️
├── lang/ 📁
    ├── en_EN.yml
    ├── fr_FR.yml
```

***
### `config.yml`🔧

This is the only file you'll normally want to modify. Controls the core behavior of the plugin.

```
starting_lives: 3           # Number of lives with which the players or server will start
global_lives: true          # true : Players will share lives with the server | false : Players will have their own lives
#death_movement: true       # Allow movement after hitting permadeath. If unset, defaults to the value of global_lives
natural_regeneration: true  # Enable or disable natural regeneration for all worlds. For the most hardcore experience, set this to 'false'
server_life_scaling: 0      # The number of lives to add when a new player joins. Supports decimal values. Requires global_lives: true
language: en_EN             # For changing the language of the plugin - NOT FULLY SUPPORTED
```

For changing the language see the [section below `lang/`](https://github.com/Chryscorelab/HardcoreLife/wiki/%E2%9A%99%EF%B8%8FConfig-files#lang)

### `lives.yml`

This file contains all lives of players OR the lives of the server. We do not recommend modifying this file directly, since several [commands](https://github.com/Chryscorelab/HardcoreLife/wiki/Commands) are provided to support this. If you do need to modify this file, the server MUST be shut down in order for changes to take effect.

```
UUID:
  lives: int
```

### `lang/`

This folder contains all translations for the plugins. (NOT FULLY SUPPORTED)

Available translations are:
```
French : fr_FR
English (Default) : en_EN
```
For helping us for the translation see [this section](https://github.com/Chryscorelab/HardcoreLife/wiki/Languages)

