- [Getting Started](#getting-started)
  - [1. Install FPM](#1-install-fpm)
    - [a) Cargo](#a-cargo)
    - [b) Manual Installation](#b-manual-installation)
    - [Verify installation](#verify-installation)
  - [Initial setup](#initial-setup)
  - [Adding Projects](#adding-projects)

# Getting Started

## 1. Install FPM
There are 2 ways of installing FPM

### a) Cargo
Cargo which is the official package manager of Rust. Install cargo at [rustup.rs](https://rustup.rs/)</br>
Once cargo is installed. You can install `FPM` with the command
```shell
cargo install --git https://github.com/Frazzer951/fpm.git
```
To install a specific release add `--tag <VERSION TAG>` to the end of the command

### b) Manual Installation
1. Download the lastest release from the [releases tab](https://github.com/Frazzer951/fpm/releases/latest). There are executables for Windows, Mac, and Linux.
2. Place the executable in a folder than can be seen by your OS's path variable, so that it can be called from anywhere

### Verify installation
1. Run the command `fpm -V`
2. You should get an output that look something like
``` shell
# fpm -V
fpm 0.4.0
```
But it will display the version you have installed.

## Initial setup
1. Run the command `fpm config init`. This will initialize your config file, you can also run `fpm config open` to open the config directory in your file manager.
2. If you would like to use a different directory for your config, set the environment variable `FPM_CONFIG_DIR` to the directory you would like to use.
3. Next set the different configuration value using the command `fpm config set`. If you call `fpm config set -h` you can see your options. For more details see the [Settings page](/Settings.md)

## Adding Projects
Once everything has been configured you can now create new project or add existing projects

- New Projects
    - `fpm new --name a_new_project --open`
    - The command above will create a new project called "a_new_project" in the `base_dir` that was set in the config.
    - See more details in the [Projects Page](/Project.md)
- Add Existing Projects
    - `fpm add --name a_new_project --directory a/project/directory/a_new_project`
    - The command above will add the project named `a_new_project` from the director `a/project/directory/` to your projects database.
    - See more details in the [Projects Page](/Project.md)
- Bulk add projects
    - `fpm add-folder .`
    - This will scan your current directory for any folders not in the project database and ask if you would like to add them.
    - See more details in the [Projects Page](/Project.md)