### Setting line numbers in vim

http://www.cyberciti.biz/faq/vi-show-line-numbers/

 :set number

### Unsetting line numbers

 :!set number

### Showing the file name

 ^G

### Always showing the file name

 vim .vimrc
 set modeline
 set ls=2

.vimrc

 set modeline  # Show file name
 set ls=2         # Show file name
 set cursorline # Highlight cursor line
 syntax on       # Syntax highlighting

### Search and Replace

http://vim.wikia.com/wiki/Search_and_replace

### PgUp and PgDn

 CTRL-f  
 CTRL-b

### Delete content from cursor down

 dG