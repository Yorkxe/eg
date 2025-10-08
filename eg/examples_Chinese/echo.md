# 輸出文字

在終端機輸出文字

    echo "Hello, world!"


輸出變數值

    echo $HOME


suppress trailing newline

    echo -n "No newline"



# 基本用法

在終端機輸出文字：

    echo "Hello, world!"


不替換變數的列印

    echo 'print ${EDITOR} exactly'



# 基本用法

將字串列印並換行

    echo <string>

`echo` 遵守 shell 的引用。單引號 (') 為強引用。避免所有字符被以控制字符解釋並阻止變量被替換。
雙引號 (") 允許變量和指令替換但忽略控制字元。

    $ echo 'What is your ${EDITOR}?'
    What is your ${EDITOR}?
    $ echo "What is your ${EDITOR}?"
    What is your vi -e?
    $ echo 'Your current directory is `pwd`'
    Your current directory is `pwd`
    $ echo "Your current directory is `pwd`"
    Your current directory is /Users/tyrion



# 關於引用變數的說明

在這些範例中，當引用環境變數 `EDITOR` 時，它會被大括號 `${EDITOR}` 括起來。
在上面的範例中，`$EDITOR` 會完成相同的操作。
由於變數替換是使用類似字串搜尋和替換的機制執行的，因此不使用大括號引用變數更容易出錯。
使用花括號是為了提高穩定性，因為通常情況下，大括號是首選。


