# 變更權限

給所有人讀、寫、執行權限

    chmod a+rwx file.txt


移除群組的寫入與執行權限

    chmod g-wx file.txt


給擁有者執行權限

    chmod u+x file.txt


移除非擁有者與非群組成員的所有權限

    chmod o-rwx file.txt



# 基本用法

新增（`+`）檔案權限：

    chmod <to-whom>+<permissions> <file>


移除（`-`）檔案權限：

    chmod <from-whom>-<permissions> <file>



# 旗標 (Flags)

權限可屬於擁有者（`u`）、群組（`g`）、其他人（`o`），三者合稱（`a`）。`ugo` 等同於 `a`。

權限有讀（`r`）、寫（`w`）、執行（`x`）。

權限用 `+` 新增，用 `-` 移除。

## 位元表示法

權限也可用數字位元遮罩表示。`7` 是 `111`，代表 `rwx`。`777` 是 `111111111`，代表三種身份皆有 `rwx`。`chmod 777` 等同於 `chmod a+rwx`：

    $ chmod 777 file.txt
    $ ls -l
    total 0
    -rwxrwxrwx  1 tyrion  group  0 Feb  5 11:40 file.txt


`4` 是 `100`，代表讀取權限。此指令將給予擁有者讀、寫、執行權限，並給予群組及其他人讀取權限：

    $ chmod 744 file.txt
    $ ls -l
    total 0
    -rwxr--r--  1 tyrion  group  0 Feb  5 11:40 file.txt



# 新增權限

給予擁有者 (`u`) 執行權限

    $ ls -l
    total 0
    -rw-r--r--  1 tyrion  group  0 Feb  5 11:40 file.txt
    $ chmod u+x file.txt
    $ ls -l
    total 0
    -rwxr--r--  1 tyrion  group  0 Feb  5 11:40 file.txt



# 移除權限

移除所有擁有權限者 (`a`) (擁有者(`u`)、群組(`g`)、其他人(`o`)) 的讀取權限 (`-r`)。 `a-r` 等同於 `ugo`

    $ ls -l
    total 0
    -rw-r--r--  1 tyrion  group  0 Feb  5 11:40 file.txt
    $ chmod a-r file.txt
    $ ls -l
    total 0
    --w-------  1 tyrion  group  0 Feb  5 11:40 file.txt


