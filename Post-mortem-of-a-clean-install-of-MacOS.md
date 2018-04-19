Some random notes, taken while performing a clean install of MacOS and applying my [.dotfiles-setup](https://github.com/epavletic/dotfiles).

## SSH Keyes
When doing a clean install, you’ll probably want to setup new SSH-keys for your computer, and make sure that Github/Bitbucket etc. have them stored. Github has a [great walk-through](https://help.github.com/articles/generating-an-ssh-key/) on this.

## Homebrew
Initially I looked forward to installing most of my apps via Homebrew casks in order to automate the process. However, I learned that there are some issues around this workflow:

- I’m a heavy [1Password](https://agilebits.com/onepassword) user, and use iCloud to sync my vault to all my devices. This leaves me no choice but to use the MAS version of 1Password, since iCloud sync is only available to MAS apps. And due to MAS sandboxing, 1Password isn’t allowed to  fill fields in the Homebrew Cask installed version of Google Chrome ([Issue here](https://github.com/caskroom/homebrew-cask/issues/1351)). I ended up just installing Chrome manually since that was easier that starting some sort of migration away from iCloud/MAS.
- I also rely on [Moom](https://manytricks.com/moom/) for window management. When the MAS started enforcing sandboxing rules, Many Tricks (the makes of Moom) [offered their MAS users a way](http://manytricks.com/blog/?page_id=2208) of migrating from the MAS version of Moom, to the direct sales version. However, for this to work you first have to download the MAS version of Moom and I ended up doing it manually and outside of Homebrew to get it right.
- I prefer to install all my apps to `/Applications`, while the default location for Brew casks is `~/Applications`. You can specify your preferred location when downloading additional apps via `brew cask install` with the additional flag `--appdir=/Applications` i.e. `$ brew cask install iterm2 --appdir=/Applications`.

## Global npm Packages
At the outset I planned to use a plain ol’ `package.json` sitting in my .dotfiles-folder and just `npm install -g` after setting up Node/npm, but the result was not pretty (at all :weary:). Since it turns out that it’s not possible to specify dependencies as "global" in a package.json (and I wanted to keep things simple and avoid `preinstall`-scripts) I took a different stab at the problem, and just set up a `globalPackages` list which I then iterated over and installed all the packages as part of the [Node setup](https://github.com/epavletic/dotfiles/blob/master/_bootstrap/setup-node.sh).

## Local Apache/MySQL/PHP-setup
There’s a ton of ways to have this set up (MAMP etc.) but this guide/setup by [Alan Ivey](https://twitter.com/alanthing) is awesome and makes great use of Homebrew Services to set up an enviroment that is easy to manage:

* [OS X 10.10 Yosemite Local Development Environment: Apache, PHP, and MySQL with Homebrew](https://echo.co/blog/os-x-1010-yosemite-local-development-environment-apache-php-and-mysql-homebrew)

If you don’t need a [Vagrant](https://www.vagrantup.com/) or [Docker](https://www.docker.com/)-based setup, I highly recommend this approach (The title says 10.10 Yosemite, but it all works just as well with El Capitan). 