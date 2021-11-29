* get mokokai.vim
```
$ mkdir -p ~/.vim/colors; cd ~/.vim
$ git clone https://github.com/tomasr/molokai
$ cp -r molokai/colors/molokai.vim ./colors/


mkdir -p ~/.vim/colors; cd ~/.vim; \
git clone https://github.com/tomasr/molokai; \
cp -r molokai/colors/molokai.vim ./colors/
```

* ~/.vimrc
```
syntax on
colorscheme molokai
set t_Co=256
```


* .giticnore  
```
*.log
*.pyc
__pycache__
db-volumes/
db.sqlite3
staticfiles
```

* ~/.vimrc  (sample)
```
set fenc=utf-8
set nobackup
set noswapfile
set autoread
set hidden
set showcmd

set number
set virtualedit=onemore
set smartindent
set visualbell
set showmatch
set laststatus=2
set wildmode=list:longest

nnoremap j gj
nnoremap k gk
syntax enable

set expandtab
set tabstop=2
set shiftwidth=2

set ignorecase
set smartcase
set incsearch
set wrapscan
set hlsearch
nmap <Esc><Esc> :nohlsearch<CR><Esc>

syntax on
colorscheme molokai
set t_Co=256

autocmd FileType python setl autoindent
autocmd FileType python setl smartindent cinwords=if,elif,else,for,while,try,except,finally,def,class
autocmd FileType python setl tabstop=8 expandtab shiftwidth=4 softtabstop=4
```