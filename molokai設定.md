
```
$ mkdir -p ~/.vim/colors
$ cd ~/.vim
$ git clone https://github.com/tomasr/molokai

$ mv molokai/colors/molokai.vim ~/.vim/colors/
```

* ~/.vimrc
```
syntax on
colorscheme molokai
set t_Co=256
```