# 列出目錄

顯示目前目錄的內容

    ls


顯示指定目錄的內容

    ls directory


顯示內容、隱藏檔案及人類可讀格式的統計資訊

    ls -alh


顯示詳細時間資訊

    ls -lT


以顏色及檔案型態指示顯示

    ls -FG



# 基本用法

顯示目錄內容：

    ls <directory>



# 顯示隱藏檔

`-a` 參數會顯示所有檔案，包括隱藏檔（以點開頭）。`.` 代表目前目錄，`..` 代表上層目錄：

    $ ls -a
    .               ..              .hidden.txt     bar.txt



# 顯示更多資訊

`-l` 參數會顯示詳細資訊，包括權限、硬連結數、擁有者、群組、位元組大小及修改日期：

    $ ls -l
    total 16
    drwxr-xr-x  4 tyrion  group  136 Feb  7 12:09 directory
    -rwxr-xr-x  1 tyrion  group    0 Feb  3 14:06 executable
    -rw-r--r--  1 tyrion  group   15 Feb  3 14:01 foo.txt
    lrwxr-xr-x  1 tyrion  group    7 Feb  3 14:06 link-to-foo.txt -> foo.txt


人類可讀的大小格式及單位可以使用 `-h` 參數顯示：

    $ ls -lh
    total 16
    drwxr-xr-x  4 tyrion  group   136B Feb  7 12:09 directory
    -rwxr-xr-x  1 tyrion  group     0B Feb  3 14:06 executable
    -rw-r--r--  1 tyrion  group    15B Feb  3 14:01 foo.txt
    lrwxr-xr-x  1 tyrion  group     7B Feb  3 14:06 link-to-foo.txt -> foo.txt


檔案型態的指示符號可以使用 `-F` 參數顯示：

    $ ls -F
    directory/    executable*    foo.txt    link-to-foo.txt@


詳細時間格式可以使用 `-T` 參數顯示：

    $ ls -lT
    total 16
    drwxr-xr-x  4 tyrion  group  136 Feb  7 12:09:34 2015 directory
    -rwxr-xr-x  1 tyrion  group    0 Feb  3 14:06:15 2015 executable
    -rw-r--r--  1 tyrion  group   15 Feb  3 14:01:12 2015 foo.txt
    lrwxr-xr-x  1 tyrion  group    7 Feb  3 14:06:40 2015 link-to-foo.txt -> foo.txt



# 有用的別名

`ls` 通常會被設定為別名，以使預設值更有用。這裡有三個基本的別名。後兩個可以用「列出詳細資訊」和「列出所有」來記憶：

    $ alias ls='ls -FG'
    $ alias ll='ls -lhF'
    $ alias la='ll -A'


