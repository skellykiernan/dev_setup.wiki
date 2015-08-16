Welcome to the myvim wiki!
# Overview

This provides an area where I can set up vim in multiple computers( different locations) and have a common setup

## Download and install
- For Vim see [Downloading VIM](http://www.vim.org/download.php)
- Also need the following before starting Vim
    - [Vundle](https://github.com/VundleVim/Vundle.vim) (click link and see Quick Start Section ) which needs git and curl
~~~ bash
$ git clone https://github.com/VundleVim/Vundle.vim.git ~/.vim/bundle/Vundle.vim
~~~
    - two further programs are also needed [ctags](http://ctags.sourceforge.net) and [the silver searcher](https://github.com/ggreer/the_silver_searcher) for the .vimrc first time
    - otherwise remove the "taglist" and "ag" Plugins from the .vimrc
## Plugins


## .vimrc

### Settings to make easier

~~~ {.vim}
"Mapped some FUNCTION keys to be more useful..

let mapleader="," "to make it easier to type

"clean whitespace from vimcasts.org
nnoremap <leader>cw :%s/\s\+$//e<CR>
~~~
