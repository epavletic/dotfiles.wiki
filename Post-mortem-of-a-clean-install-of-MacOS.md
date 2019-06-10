Some random notes, taken while performing a clean install of MacOS and applying my [.dotfiles-setup](https://github.com/epavletic/dotfiles).

## SSH Keyes
When doing a clean install, you’ll probably want to setup new SSH-keys for your computer, and make sure that Github/Bitbucket etc. have them stored. Github has a [great walk-through](https://help.github.com/articles/generating-an-ssh-key/) on this.

## Homebrew
Initially I looked forward to installing most of my apps via Homebrew casks in order to automate the process. However, I learned that there are some issues around this workflow:

- I rely on [Moom](https://manytricks.com/moom/) for window management. When the MAS started enforcing sandboxing rules, Many Tricks (the makes of Moom) [offered their MAS users a way](http://manytricks.com/blog/?page_id=2208) of migrating from the MAS version of Moom, to the direct sales version. However, for this to work you first have to download the MAS version of Moom and I ended up doing it manually and outside of Homebrew to get it right.