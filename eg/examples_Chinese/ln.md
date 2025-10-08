# 建立連結

建立 file.txt 的硬連結

    ln file.txt hardlink.txt


建立 file.txt 的符號（軟）連結

    ln -s file.txt symlink.txt


建立目錄的符號連結

    ln -s /path/to/dir link-to-dir



# 基本用法

建立硬連結：

    ln <source> <link>


建立符號（軟）連結：

    ln -s <source> <link>



# 符號連結 Symbolic Links (symlinks)

使用 `s` 標籤建立符號連結

    $ ln -s foo.txt link-to-foo.txt
    $ ls -lF
    total 8
    -rw-r--r--  1 tyrion  group  0 Feb  3 14:13 foo.txt
    lrwxr-xr-x  1 tyrion  group  7 Feb  3 14:14 link-to-foo.txt@ -> foo.txt



# 硬連結 Hard Links

忽略 `s` 標籤

    $ ln foo.txt hard-link-to-foo.txt
    $ ls -lF
    total 0
    -rw-r--r--  2 tyrion  group     0B Feb  3 14:13 foo.txt
    -rw-r--r--  2 tyrion  group     0B Feb  3 14:13 hard-link-to-foo.txt


