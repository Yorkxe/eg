# 分頁顯示

將檔案分頁輸出到標準輸出

    more file.txt


從第 25 行開始分頁顯示檔案

    more +25 file.txt


從第一個包含 "pattern" 的行開始分頁顯示檔案

    more +/"pattern" file.txt



# 基本用法


在 `stdout` 上分頁顯示檔案內容：

    more <file>


進入 `more` 後可用 `j` 下捲、`k` 上捲、`q` 離開。