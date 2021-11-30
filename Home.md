* PizaCloud サーバ作成　　
![image](https://user-images.githubusercontent.com/11189596/144038893-6f06838f-7d3f-4e35-8c7d-dfeb071cde93.png)  
￼

* vim .gitconfig  
```
[user]
        email = you@example.com
        name = Your Name
[core]
        editor = vim -c \"set fenc=utf-8\"
[credential]
        helper = store
```

* get mokokai.vim  
```
mkdir -p ~/.vim/colors; cd ~/.vim; \
git clone https://github.com/tomasr/molokai; \
cp -r molokai/colors/molokai.vim ./colors/
```

* vim ~/.vimrc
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
set tabstop=4
set shiftwidth=4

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
````

* vim .gitignore  
```
*.log
*.pyc
__pycache__
db-volumes/
db.sqlite3
staticfiles
```



