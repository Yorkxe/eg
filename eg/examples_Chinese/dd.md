# dd

複製 original.txt 並以 copy.tet 命名

    dd if=./original.txt of=copy.txt


省略 original.txt的前5個位元組並顯示剩下的文字

    dd bs=1 skip=5 if=./original.txt



# 基礎用法

`dd` 是強大的工具。如果使用不當可能損壞硬碟，所以指定輸入和輸出檔案時務必格外小心

將從輸入 (stdin) 讀取的內容複製到輸出 (stdout)

    dd


將輸入的檔案複製到輸出檔案

    dd if=<input-file> of=<output-file>



# 省略開頭的字節

`dd` 可用於跳過檔案開頭的字節，特別是在手動處理包含一些人類可讀位元組後的壓縮檔案

此命令將輸入和輸出區塊大小設為 1 位元組（`bs=1`），並且將跳過前 24 個區塊（`skip=24`），將檔案從 25 個位元組開始列印
到標準輸出：

    dd if=inFile.txt bs=1 skip=24

此命令也會列印檔案從 25 個位元組開始的部分，但使用 24 個位元組的區塊大小（`bs=24`）並跳過一個區塊（`skip=1`）：

    dd if=inFile.txt bs=24 skip=1