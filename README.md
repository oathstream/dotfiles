# dotfiles
My configurations for Fedora Sway spin.

## Getting Started
To install the configuration you just needs to run the cfg-install script with the following comand:
```bash
curl -Lks https://gist.githubusercontent.com/oathstream/72f4535c329f7f8f157dc052a6c6ce79/raw/168dd237c59c9230585328c1f876049c1b9ce512/cfg-install.sh | /bin/bash
```

## Usage
The installation expose the "config" command which lets you perform regular git actions to manage your configurations.
```bash
config status
config add .vimrc
config commit -m "Add vimrc"
config add .bashrc
config commit -m "Add bashrc"
config push
```
