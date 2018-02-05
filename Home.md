Welcome to the x-vim wiki!
==========================

## Startup

- vimtutor
- vimtutor zh

## Modes

- Normal
    - Esc / Ctrl+[
- Insert
    - a/A c/C i/I o/O s/S
- Visual
    - v/V/Ctrl-V
    - :help visual-block
    - :help visual-operators
    - :help blockwise-operators
- Cmdline
    - : / ?
- Select
    - gh(NORMAL) / Ctrl-G(VISUAL)
- Ex
    - Q / :visual

## move(text)

- h/j/k/l
- 0/$
- w/W
- e/E
- b/B
- f/F
- t/T
- ;
- gg/G/NG/gj/gkgf/gi/''/CTRL-O/CTRL-I
- gd/gD/g]
- (/) {/} / [[/]]

## move(screen)

- H/M/L
- CTRL-F/B/D/U/E/Y
- zt/zz

## editor

- x / X
- s / S
- yy/Nyy/y$
- p / P
- J
- u / C-R
- .

## text-objects

- a/i
- w W s p { } [ ] ( ) < > " ' \`
- cip dip yip vip =ip >ip
- c d v y = >
- :help text-objects
- :help operator

## search

- /keyword
- ?keyword
- n/N/*

## replace

- r / R
- :1,10s/old/new/g
- :%s/old/new/g
- :%s/old/new/gc

## map

- n/x/v/i/c
- nore 非递归映射
- :verbose cmap
- :help map-modes
- :help keycode

## Fold

- zf
- zo/zc
- zR/zM
- mkview / loadview
- :help fold.txt
- :help foldmethod
- :help foldmarker

## Split screen

- :sp/:vsp
- C-w/w/h/j/k/l
- C-w/+/-

## Buffer

- buffers
- new
- bn
- bp
- bf
- bl
- bd!

## Diff

- [c
- ]c
- dp
- do
- diffupdate

## Macro

- qK/@K
- :help recording

## ctags

- ctags --list-languages
- Ctrl-]/t

## Complete

| 快捷键	       | 功能                        |
| -----------------|-----------------------------|
| `Ctrl-X_Ctrl-L`  | 整行补全                    |
| `Ctrl-X_Ctrl-N/P`| 根据当前文件里关键字补全    |
| `Ctrl-X_Ctrl-K`  | 根据字典补全                |
| `Ctrl-X_Ctrl-T`  | 根据同义词字典补全          |
| `Ctrl-X_Ctrl-I`  | 根据头文件内关键字补全      |
| `Ctrl-X_Ctrl-]`  | 根据标签补全                |
| `Ctrl-X_Ctrl-F`  | 补全文件名                  |
| `Ctrl-X_Ctrl-D`  | 补全宏定义                  |
| `Ctrl-X_Ctrl-V`  | 补全vim命令                 |
| `Ctrl-X_Ctrl-U`  | 用户自定义补全方式          |
| `Ctrl-X_Ctrl-S`  | 拼写建议                    |
| `Ctrl-N/P` 	   | 根据`cpt`设置的搜索列表补全 |
| `Ctrl-X_Ctrl-O`  | 全能补全                    |

- :help `i_CTRL-X_CTRL-L`
- :help `i_CTRL-N`
- :help ins-completion
- :help cpt
- :help new-omni-completion

```vim
filetype plugin on
set completeopt-=preview
iabbrev ipdb import ipdb; ipdb.set_trace()
```

## Plugin

- [ctrlp.vim](https://github.com/kien/ctrlp.vim)
- [ultisnips](https://github.com/SirVer/ultisnips)
- [vim-airline](https://github.com/vim-airline/vim-airline)
- [ag.vim](https://github.com/rking/ag.vim)
- [syntastic](https://github.com/scrooloose/syntastic)
- [nerdcommenter](https://github.com/scrooloose/nerdcommenter)
- [YouCompleteMe](https://github.com/Valloric/YouCompleteMe)
- [vim-easymotion](https://github.com/easymotion/vim-easymotion)
- [delimitMate](https://github.com/Raimondi/delimitMate)
- [vim-easy-align](https://github.com/junegunn/vim-easy-align)
- [tagbar](https://github.com/majutsushi/tagbar)
- [nerdtree](https://github.com/scrooloose/nerdtree)
- [vim-authorinfo](https://github.com/hhktony/vim-authorinfo)

## Profiling

```bash
time vim
vim --startuptime vim.log
vim -u NONE --startuptime vim-NONE.log
vim -c 'profile start vim.log' -c 'profile func *' -c 'q'
vim --cmd 'profile start vimrc.profile' --cmd 'profile! file ~/.vimrc'

wget https://raw.githubusercontent.com/bchretien/vim-profiler/master/vim-profiler.py
python vim-profiler.py -n 30
```

## Vimscript

- echo &number
- echo $TERM
- echo @a
- echo has('python')
- :help usr_41.txt

## Help

- :help user-manual
- :help version-7.4

## More

- [Vim Cheat Sheet](http://michael.peopleofhonoronly.com/vim/)
- [Vim_Tips_Wiki](http://vim.wikia.com/wiki/Vim_Tips_Wiki)
- [x-vim](https://github.com/x-vim)
