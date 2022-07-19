- [Create New Projects](#create-new-projects)
  - [Command](#command)
    - [Options](#options)

# Create New Projects

This is one of the main functions of FPM, creating projects.

## Command
```shell
fpm new [OPTIONS] --name <name>
```

### Options
| Options   | Flag           | Required           | Meaning                                                                                                                        |
| --------- | -------------- | ------------------ | ------------------------------------------------------------------------------------------------------------------------------ |
| Name      | -n --name      | :heavy_check_mark: | The name of the project                                                                                                        |
| Directory | -d --directory | :x:                | The Base Directory to place the project in. Optional if `Base Dir` is not set in config. If set, will overide value in config. |
| Type      | -t --type      | :x:                | The Type of the project, usually the main language of the project. i.e. rust, c++, python, etc.                                |
| Category  | -c --category  | :x:                | The Category of the project. Commonly used to separate work projects from the rest. i.e. work. third-party, etc.               |
| Template  | --t --template | :x:                | All of the template files to use when making the project folder. Ex. `--t rust readme`                                         |
| Git URL   | -g --git-url   | :x:                | Clone a git repo into the folder instead of using templates. Ex. `-g https://github.com/Frazzer951/fpm.git`                    |
| Open      | -o --open      | :x:                | If this flag is set, then the folder for the new project will be opened once created                                           |
