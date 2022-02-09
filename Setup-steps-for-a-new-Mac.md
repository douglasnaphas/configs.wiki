On a new Mac, I generally want to do the following.

## Install programs
1. Chrome
1. 1Password
1. Firefox
1. Homebrew
1. iTerm2
1. tmux (`brew install tmux`)
1. VS Code

## Sign in to sites
1. Gmail
1. 1Password
1. GitHub

## Set up a recent version of Bash as the default shell
1. `brew install bash`, so that I can get a recent Bash version. The version that comes with Macs is version 3, held back from later ones due to licensing issues.
1. `cd /usr/local/bin && sudo ln -sfn /opt/homebrew/bin/bash bash`, replacing `/opt/homebrew/bin/bash` with the installed `bash` path from Homebrew as needed.# 
1. `sudo echo '/usr/local/bin/bash >> /etc/shells && sudo chsh -s /usr/local/bin/bash` to [change the default login shell](https://www.howtogeek.com/444596/how-to-change-the-default-shell-to-bash-in-macos-catalina/).

## Configure iTerm2 to show useful info at the top
https://iterm2.com/documentation-status-bar.html

> Go to Preferences > Profiles > Session. Turn on Status bar enabled. Then click Configure Status Bar to begin setting up your status bar configuration.

## Load an iTerm2 color scheme
https://iterm2colorschemes.com/

I currently prefer [primary](https://raw.githubusercontent.com/mbadolato/iTerm2-Color-Schemes/master/schemes/primary.itermcolors).

## Set up a GitHub SSH key