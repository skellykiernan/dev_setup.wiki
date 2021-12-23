Welcome to the command line wiki!

# Overview

This repositories stores the configuration of my command line related tools which allows me to have a common setup on multiple computers, plus also to act as a reference for operating the different tools. 

[VIM](VIM)
# Vim

The granddaddy vim ( well I use gvim mostly these days)

## Download and install

- For Vim see [Downloading VIM](http://www.vim.org/download.php)
- Also need the following before starting Vim
    - [Vundle](https://github.com/VundleVim/Vundle.vim) (click link and see Quick Start Section ) which needs git and curl
~~~bash
$ git clone https://github.com/VundleVim/Vundle.vim.git ~/.vim/bundle/Vundle.vim
~~~

- even more needed
    - two further programs are also needed [ctags](http://ctags.sourceforge.net) and [the silver searcher](https://github.com/ggreer/the_silver_searcher) for the .vimrc first time
    - otherwise remove the "taglist" and "ag" Plugins from the .vimrc

## Plugins

Here is a links to the plugins used with links there development sites to provide a reference on their operation(but explore the vim :help for details)

- [Vundle]() plugin management
- [snipmate](https://github.com/garbas/vim-snipmate/blob/master/README.md) and [snippets](https://github.com/honza/vim-snippets/blob/master/README.md) ah snipping = typewriter typing by itself
- [tabular](https://github.com/godlygeek/tabular)
- [vim-indent-guides](https://github.com/nathanaelkane/vim-indent-guides)
- [vim-airline](https://github.com/vim-airline/vim-airline)
- [DirDiff.vim](https://github.com/will133/vim-dirdiff)

## vim references

  -  [vim graphical cheatsheet](http://www.viemu.com/a_vi_vim_graphical_cheat_sheet_tutorial.html) 
  -  [vundle tip 7 tricks](https://github.com/VundleVim/Vundle.vim/wiki/Tips-and-Tricks)

### Settings to make easier

~~~ {.vim}
"Mapped some FUNCTION keys to be more useful..

let mapleader="," "to make it easier to type

"remove trailing whitespace from vimcasts.org
nnoremap <leader>tw :%s/\s\+$//e<CR>
~~~

# Tmux

   TBD

# clang-format

   TBD