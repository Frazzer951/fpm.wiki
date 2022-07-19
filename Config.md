- [Settings](#settings)
  - [Settings Options](#settings-options)
  - [Sub-Commands](#sub-commands)
  - [Set Options](#set-options)
    - [Command](#command)
    - [Options](#options)

# Settings
The configs that defined how FPM should operate

## Settings Options
| Option       | Required           | Meaning                                                                                                                                                                                                |
| ------------ | ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| base_dir     | :x:                | The base directory to use when creating projects. Setting this will eliminate the need to specify a directory everytime you wish to create a project. Ex. `C:\dev` or `/home/frazzer/dev`              |
| template_dir | :x:                | The directory that user templates are stored in. If no value is set it will look in `base_dir/templates`                                                                                               |
| git_command  | :heavy_check_mark: | The clone command to use when you pass a git url. Use `{FPM_GIT_URL}` to specify where the url should go in the command. Ex. `git clone {FPM_GIT_URL} .`                                               |
| config_dir   | :x:                | The directory of where the config file should be held. This value is not set in the config file, but instead as the environment variable `FPM_CONFIG_DIR`. Ex. `/home/frazzer/.config/fpm_config.toml` |

## Sub-Commands
| Command | Use                                            |
| ------- | ---------------------------------------------- |
| init    | Initialize the config file with default values |
| open    | Open the folder where the config is stored     |
| set     | Set different values in the config             |

## Set Options
Set the values for options in the config

### Command
```shell
fpm config set <setting> <value>
```

### Options
| Options | Required           | Meaning                                                 |
| ------- | ------------------ | ------------------------------------------------------- |
| Setting | :heavy_check_mark: | Setting to change (base_dir, template_dir, git_command) |
| Value   | :heavy_check_mark: | The value to set it to                                  |
