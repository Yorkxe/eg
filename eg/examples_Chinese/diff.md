# 比較差異

輸出兩個檔案的差異

    diff a.txt b.txt


以上下文格式（如 git）顯示差異

    diff -u a.txt b.txt


比較兩個目錄的差異

    diff -r dir1/ dir2/


將差異存成名為 diff.patch 的 patch 檔

    diff -u a.txt b.txt >diff.patch



# 基本用法

顯示兩個檔案的差異：

    diff <original> <modified>


用上下文格式（-u）輸出的對大多數用戶來說較易閱讀，也是許多版本控制系統的預設輸出格式。它會顯示變更行的前後文，新增的部分以 `+`，刪減的部分以 `-` 標示：

    diff -u <original> <modified>


更精確地說，`diff` 會嘗試以最少的行插入與刪除，將一個檔案轉換成另一個。



# 基本輸出

預設情況下，`diff` 輸出包含編輯行為（新增 a、修改 c、刪除 d）、原始檔與修改後檔案內容。

編輯動作會以原始檔行號附加 a/c/d，再加上修改後檔案行號表示。兩檔內容以 `---` 分隔。

例如，這段輸出代表原始檔第5行是 `line five`，修改後變成 `line five modified`：

    5c5
    < line five
    ---
    > line five modified


對於新增和刪除的情況，僅顯示修改後或原始檔的內容。



# 統一上下文 (Unified Context)

統一上下文是建立補丁檔案的常用格式，這些補丁文件可以使用 `patch` 指令應用。
它也是許多版本控制系統（包括 git）使用的輸出格式。
統一上下文意味著 `diff` 會顯示由三行未更改內容包圍的更改，以顯示上下文。
該文件的輸出被稱為 “塊” (hunk)。輸出也會顯示被比較的兩個檔案的檔名，
以及顯示的區塊的來源。
考慮以下文件。

原始檔案，`a.txt`

    this is line one
    and line two
    here is line three
    line four
    fifth is line five
    line six
    line seven is heaven
    line eight
    line nine is fine
    finally, line ten


以及修改過後的辦本稱為 `b.txt`

    this is line one
    and line two
    here is line three
    line four
    line five in b.txt
    line six
    line seven is heaven
    line eight
    line nine is fine

在 `b.txt` 第 5 行被修改過且第 10 行被刪除。觀察 `diff` 搭配 `u` 選項如何產生統一上下文

    $ diff -u a.txt b.txt
    --- a.txt 2015-05-30 17:29:57.000000000 -0700
    +++ b.txt 2015-05-30 17:30:31.000000000 -0700
    @@ -2,9 +2,8 @@
     and line two
     here is line three
     line four
    -fifth is line five
    +line five in b.txt
     line six
     line seven is heaven
     line eight
     line nine is fine
    -finally, line ten

兩個檔案中都存在以空格開頭的行。以單一 `-` 開頭的行僅出現在原始檔案中，而以
單一 `+` 開頭的行僅出現在修改後的檔案中。
換句話說，以單一 `-` 開頭的行已被刪除，而以單一 `+` 開頭的行已被新增。

以 `---` 在前的檔案名稱是用來比較的原始檔案，而以 `---` 開頭的為已被修改過的檔案

以 `@@` 開頭的行顯示了 “塊” (hunk) 的範圍。
以 `-` 開頭的範圍是原始文件中的範圍 (`-2,9`)，而以 `+` 開頭的位址顯示了修改後的檔案中的範圍 (`-2,8`)。
 
範圍的第一個數字表示給定區塊在檔案中的開始位置。
`-2` 表示顯示的區塊從原始檔案的第 2 行開始，而
`+2` 表示區塊從修改後檔案的第 2 行開始。

範圍中的第二個數字表示輸出總共有多少行來自文件。
在 `-2,9` 中，9 表示在顯示的所有行中，9 行來自原始文件。換句話說，以
空格或單一 `-` 開頭的行數總計為 9。同時，在 `+2,8` 中，8 表示
以空格或單一 `+` 開頭的行數總計為 8。

