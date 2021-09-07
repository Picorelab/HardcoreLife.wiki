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

This file contains three things, Is the configuration of the plugin, only him must be modified.

```
starting_lives: 3    -- Number of lives with which the players or server will start
global_lives: True   -- `True` : Players will share theirs lifes with the server
lang: en_EN          -- For changing the language of the plugin see above
```

For changing the language see the [section below `lang/`](https://github.com/Chryscorelab/HardcoreLife/wiki/%E2%9A%99%EF%B8%8FConfig-files#lang)

### `lives.yml`

This file contains all lives of players OR the lives of the server.

```
UUID:
  lives: int
```

### `lang/`

This folder contains all translations for the plugins.

Actual translation are :
```
French : fr_FR
English (Default) : en_EN
```
For helping us for the translation see [this section](https://github.com/Chryscorelab/HardcoreLife/wiki/Languages)
```

```
