On a new Mac, I generally want to do the following.

## Install programs
1. Chrome
1. 1Password
1. Firefox
1. Homebrew
1. iTerm2
1. tmux (`brew install tmux`)
1. VS Code, with extensions:
    1. Prettier
    1. ESLint
    1. Live Share
    1. Makefile Tools
    1. Night Owl color theme
    1. indent-rainbow
    1. ~~Rainbow Brackets~~ Go into Settings, search for "Brackets," and enable bracket pair colorization and bracket guides to activate this now native feature of VS Code.
1. [nvm](https://github.com/nvm-sh/nvm#install--update-script)
1. pyenv

## Apply VS Code settings
1. Most importantly, check the box for _Workbench > Editor: Wrap Tabs_.
1. Set _Editor: Word Wrap_ to _on_.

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

## Set up GitHub SSH keys
### Generate keys
For each GitHub account I want to set up for SSH access, create an SSH key like `ssh-keygen -t rsa -C "github douglasnaphas mbx 20xx-xx"`. Put each key pair in files named to indicate the identity they represent, like `/Users/dougnaphas/.ssh/id_rsa_github_douglasnaphas` and `/Users/dougnaphas/.ssh/id_rsa_github_douglasnaphas.pub`.

### ~/.ssh/config
Put something like the following in `~/.ssh/config`.

```
# Based on:
# https://gist.github.com/oanhnn/80a89405ab9023894df7
# Default github account: douglasnaphas
Host github.com
	AddKeysToAgent yes
	HostName github.com
	IdentityFile ~/.ssh/id_rsa_github_douglasnaphas
	IdentitiesOnly yes

# My Company github account: dnaphas-my-company
Host github-my-company
	AddKeysToAgent yes
	HostName github.com
	IdentityFile ~/.ssh/id_rsa_github_dnaphas-my-company
	IdentitiesOnly yes

```

### ~/.gitconfig
Put something like the following in ~/.gitconfig

```
[core]
	editor = vim
	excludesFile = /Users/dougnaphas/.gitignore
[user]
	name = Douglas Naphas
[pull]
	rebase = false
```

If using multiple Git identities, then on each clone I'll have to run `git config user.email douglasnaphas@gmail.com` or `git config user.email dnaphas@my-company.com`.

### Add keys to GitHub
Add the public keys in Settings in GitHub.

[Confirm each works](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/testing-your-ssh-connection) with `ssh -T git@github.com`, `ssh -T git@github-my-company`, or `ssh -i ~/.ssh/id_rsa_github_dnaphas-my-company -T git@github.com`. 