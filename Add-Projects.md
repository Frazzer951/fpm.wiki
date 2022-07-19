- [Add Projects](#add-projects)
  - [Add a Single Project](#add-a-single-project)
    - [Command](#command)
    - [Options](#options)
    - [Example Usage](#example-usage)
  - [Add Multiple Projects from a Parent Directory](#add-multiple-projects-from-a-parent-directory)
    - [Command](#command-1)
    - [Options](#options-1)
    - [Example Usage](#example-usage-1)

# Add Projects
Add existing projects to the FPM Database to better manage them.

## Add a Single Project
Add a single folder to the project database

### Command
```shell
fpm add [OPTIONS] --name <name> --directory <directory>
```

### Options
| Options   | Flag           | Required           | Meaning                                                                                                          |
| --------- | -------------- | ------------------ | ---------------------------------------------------------------------------------------------------------------- |
| Name      | -n --name      | :heavy_check_mark: | The name of the project                                                                                          |
| Directory | -d --directory | :heavy_check_mark: | The directroy the project is stored in                                                                           |
| Type      | -t --type      | :x:                | The Type of the project, usually the main language of the project. i.e. rust, c++, python, etc.                  |
| Category  | -c --category  | :x:                | The Category of hte project. Commonly used to separate work projects from the rest. i.e. work. third-party, etc. |

### Example Usage
```shell
fpm add -n fpm -d /home/frazzer/dev/rust/fpm -t rust
```

## Add Multiple Projects from a Parent Directory
Bulk add projects from a directory. The folder name will be used as the project name. You will have to answer yes or no (y/n)
to the prompts to determine if a folder will get added to the database. If a folder is already added, it will get skipped

### Command
```shell
fpm add-folder [OPTIONS] <path>
```

### Options
| Options  | Flag          | Required | Meaning                                                                                                          |
| -------- | ------------- | -------- | ---------------------------------------------------------------------------------------------------------------- |
| Type     | -t --type     | :x:      | The Type of the project, usually the main language of the project. i.e. rust, c++, python, etc.                  |
| Category | -c --category | :x:      | The Category of hte project. Commonly used to separate work projects from the rest. i.e. work. third-party, etc. |

### Example Usage
Add all the folder under the directory `/home/frazzer/dev/rust` to the database with the type `rust`
```shell
fpm add-folder -t rust /home/frazzer/dev/rust
```
