- [Add Projects](#add-projects)
  - [Add a Single Project](#add-a-single-project)
    - [Command](#command)
    - [Options](#options)
    - [Example Usage](#example-usage)
  - [Add Multiple Projects from a Parent Directory](#add-multiple-projects-from-a-parent-directory)

# Add Projects

Add existing projects to the FPM Database to better manage them.

## Add a Single Project

### Command
`fpm add [OPTIONS] --name <name> --directory <directory>`

### Options
| Options   | Flag           | Required           | Meaning                                                                                                          |
| --------- | -------------- | ------------------ | ---------------------------------------------------------------------------------------------------------------- |
| Name      | -n --name      | :heavy_check_mark: | The name of the project                                                                                          |
| Directory | -d --directory | :heavy_check_mark: | The directroy the project is stored in                                                                           |
| Type      | -t --type      | :x:                | The Type of the project, usually the main language of the project. i.e. rust, c++, python, etc.                  |
| Category  | -c --category  | :x:                | The Category of hte project. Commonly used to separate work projects from the rest. i.e. work. third-party, etc. |

### Example Usage
`fpm add -n fpm -d /home/frazzer/dev/rust/fpm -t rust`

## Add Multiple Projects from a Parent Directory
