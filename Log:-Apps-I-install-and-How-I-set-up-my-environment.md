The purpose of this page is to record how I set up on my new workbook, in order to write a full script to handle the process. Apps I install and how I set up my environment. Helpful resources etc.

**Apps and Tools** 

According to the Preferred order :-

## First things first
- Google Chrome (Browser)

## Setup my Terminal
- [iterm2](https://www.iterm2.com/downloads.html)
- [oh-my-zsh](https://github.com/robbyrussell/oh-my-zsh)
- [Install brew](http://brew.sh)

### Setup dot files
- Clone my dotfile repository and run the setup.sh script

### Install the Powerline theme and Awesome Powerline fonts
- [Powerline9k for oh-my-zsh](https://github.com/bhilburn/powerlevel9k/wiki/Install-Instructions#option-2-install-for-oh-my-zsh)
- [Powerline-Awesome Fonts] (https://github.com/elken/dotfiles/blob/master/.fonts/Inconsolata%2BAwesome.ttf)

### Final Tweaks
- Choose the `Blinking Cursor` for Cursor
- [Install the material dark theme] (https://cdn.rawgit.com/stoeffel/material-iterm/1.0.2/stable/material-dark.itermcolors)

## Setup Vim
- run the ./update_bundles script in ~/.vim directory

  In addition to running the update_bundles file, I installed the following additional modules (these should go into the update_bundles script and should be edited as soon as the issue is closed):
  - [vim-material-theme] (https://github.com/tosinadesanya/vim-material-theme.git)
  - [syntastic](https://github.com/scrooloose/syntastic.git)
  - [vim-airline](https://github.com/vim-airline/vim-airline)
  - [vim-airline-themes] (https://github.com/vim-airline/vim-airline-themes)
  


## Set up the Node Environment
- [Install Node and npm](https://nodejs.org/en/download/)
- Install nvm with `brew install nvm`

## Set up Sublime Text
- [Install Sublime Text](https://www.sublimetext.com/)
- [Install the PackageControl manager] (https://packagecontrol.io/installation)
- [Install inconsolata] (https://github.com/google/fonts/blob/master/ofl/inconsolata/Inconsolata-Regular.ttf)
- Install the Material theme via Package Control (Cmd + Shift + P)
- Install SublimeLinter theme via Package Control
- Install SublimeLinter-jshint via Package Control
- [Install jshint] (http://jshint.com/install/)