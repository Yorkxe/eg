# awk

列印匹配 `foo` 的行

    awk '/foo/' input.txt


匹配 foo，依空白分割，並列印分割陣列的第一個元素

    awk '/foo/ { print $1 }' input.txt


使用 `:` 作為欄位分隔符

    awk -F:



# 基本用法

從檔案中列印部分行：

    awk '/<pattern>/' <inputfile>

根據 POSIX 樣式的正則表達式的要求， `<pattern>` 需要用斜線包住

將所有傳給 `awk` 的內容用單引號包住，並指定輸入檔案名稱。

更複雜的匹配可以寫在大括號內。例如，這個指令會列印所有匹配 foo 的行：

    awk '/foo/ { print }' input.txt



# 列印匹配的行

`awk` 預設會列印行，所以不搭配指令就會印出匹配的所有行。`$0` 代表所有匹配的行。以下三個指令等價，都會列印出檔案中符合 `foo` (`/foo/`) 的每一行（不顯示輸出）：

    $ awk '/foo/' input.txt
    $ awk '/foo/ { print }' input.txt
    $ awk '/foo/ { print $0 }' input.txt



# 欄位與分隔

`awk` 會把每一行分成「欄位」陣列，類似 `split`，預設用空白分割。

欄位用 `$` 加索引表示，`$2` 代表這行的第二個欄位。

欄位是從 1 開始編號的，也就是 `$2` 代表檔案的第二欄。

`thrones.txt`：

    Tyrion   Lannister    555.360.1234
    Jamie    Lannister    555.360.9876
    Jon      Snow         555.206.4444
    Arya     Stark        555.206.1111

匹配 `Lannister` 的行，列印第一個欄位（以空白分割）：

    $ awk '/Lannister/ { print $1 }' thrones.txt
    Tyrion
    Jamie



# For 迴圈

可以用 for 迴圈列印一行中的所有欄位。這裡 `NF` 是 `input.txt` 每行的欄位數。匹配所有行以及列印所有欄位 (不給定任何樣式) ，預設以空白分割並列印所有欄位：

    awk '{ for (i = 1; i < NF; i++) print $i }' input.txt


