# 文字搜尋工具

在檔案中搜尋包含 "pattern" 的行

    grep "pattern" file.txt


遞迴搜尋目錄下所有檔案

    grep -r "pattern" directory/


搜尋時忽略大小寫

    grep -i "pattern" file.txt


在搜尋結果顯示行號

    grep -n "pattern" file.txt


只搜尋完整單字

    grep -w "pattern" file.txt



# 基本用法

在檔案中搜尋包含 "pattern" 的行

    grep "pattern" file.txt



# 尋找不符合的行

使用 `-v` 標誌印出不符合模式的行。這會印出所有不包含 z 的行（`-v "z"`）：

    grep -v "z" input.txt



# 印出檔案名稱

使用 `-l` 標誌顯示在目標資料夾中包含符合項目的檔案名稱，而不是符合的行本身：

    grep -r -l "target_pattern" directory


使用 `-L` 標誌顯示在目標資料夾中不包含符合項目的檔案名稱：

    grep -r -L "unwanted_pattern" directory



# 正規表達式和 `egrep`

可以使用 `-e` 標誌將正規表達式傳遞給 `grep`。`egrep` 等同於使用 `-e` 標誌。

底下為範例使用的檔案內容：

    $ cat input.txt
    1 2 3
    omega
    alpha foo
    alpha bar
    baz omega
    4 5 6


符合以 `alpha` 開頭（`^`）的行（`^alpha`）：

    $ grep -e "^alpha" input.txt
    alpha foo
    alpha bar


符合以 `omega` 結尾（`$`）的行（`omega$`）：

    $ grep -e "omega$" input.txt
    omega
    baz omega


符合包含 `a` 和 `o` 且中間有 0 個或多個字元（`.*`）的任何行：

    $ grep -e "a.*o" input.txt
    alpha foo
    baz omega


符合包含 `z` 或 `f`（`[zf]`）的任何行：

    $ grep -e "[zf]" input.txt
    alpha foo
    baz omega


符合包含 `hello` 或 `world` 的任何行：

    $ grep "hello\|world" input.txt
    hello alpha
    omega world


符合包含 a 到 z 小寫或大寫字母（`[a-zA-Z]`）的所有行：

    $ grep -e "[a-zA-Z]" input.txt
    omega
    alpha foo
    alpha bar
    baz omega


符合包含數字（`[0-9]`）的所有行：

    $ grep -e "[0-9]" input.txt
    1 2 3
    4 5 6


符合包含空白字元（`[[:space:]]`）的所有行：

    $ grep -e "[[:space:]]" input.txt
    1 2 3
    alpha foo
    alpha bar
    baz omega
    4 5 6



# 固定表達式和 `fgrep`

`fgrep` 比 `grep` 和 `egrep` 快，但只接受固定表達式。這會符合包含確切序列 `.*`（`'.*'`）的行。使用引號是為了防止 shell 展開萬用字元 `*`：

    fgrep '.*' input.txt



# 搜尋壓縮檔案

`zgrep`、`zegrep` 和 `zfgrep` 的行為與 `grep`、`egrep` 和 `fgrep` 完全相同，但它們操作壓縮和 gzip 檔案。上述顯示的相同範例將與 `z*grep` 工具一起運作。
