# 打包與壓縮工具

建立 tar 封存檔

    tar -cvf archive.tar files/


解壓縮 tar 封存檔

    tar -xvf archive.tar


建立 gzip 壓縮的 tar 檔

    tar -czvf archive.tar.gz files/


解壓縮 gzip 壓縮的 tar 檔

    tar -xzvf archive.tar.gz


列出 tar 封存檔內容

    tar -tvf archive.tar



# 基本用法

建立 tar 封存檔：

    tar -cvf <archive.tar> <files>
    tar vfc <name-of-tar-file> <directory-to-tar>



# 記憶旗幟

`tar` 非常繁瑣。標誌不需要在前面添加連字符，而是直接打包到命令列的第一個單字。
前導連字符會破壞某些實作或要求命令順序。例如，`tar vfx` 可能可以正常工作，但使用連字符時則需要先使用 `tar -xvf`，並且先使用 `x` 標誌。
為了獲得最大的可移植性，最好不使用連字符，因此此處的範例均未使用連字符。

你幾乎總是需要 `vf`。 `v` 會詳細列出正在操作的文件，而 `f` 表示你正在從檔案讀取，而不是 `stdin`。
如果你記得 `tar` 非常繁瑣，那麼你就能記得 `vf`：`vf`。

使用 `x` 從 tar 檔案中提取內容。使用 `c` 將內容壓縮到 tar 文件。

您只需記住 g-zipping 是 `z`，b-zipping 是 `j`。



# 壓縮

將資料夾 (`c`) 使用 g-zipped (`z`) 壓縮

    tar vfcz z_zipped_directory.tar.gz directory


將資料夾 (`c`) 使用 b-zipped (`j`) 壓縮

    tar vfcj b_zipped_directory.tar.bz2 directory

將資料夾 (`c`) 使用 xz-zipped (`j`) 壓縮


    tar vfcJ xz_zipped_directory.tar.xz directory



# 解壓縮

解壓縮（`x`）並解壓縮 g-zipped（`z`）檔案

    tar vfxz g_zipped_archive.tar.gz

解壓縮（`x`）並解壓縮 b-zipped（`j`）檔案：

    tar vfxj b_zipped_archive.tar.bz2

解壓縮（`x`）並解壓縮 g-zipped（`j`）檔案：

    tar vfxJ xz_zipped_archive.tar.xz



## 部分解壓縮

從一個 tar 文件解壓縮部分內容 (`directory/foo.txt`)

    tar vfx archived_directory.tar directory/foo.txt



# 顯示內容

不解壓縮只列出 (`t`) tar 文件內容

    $ tar vft tarred_directory.tar
    drwxr-xr-x  0 tyrion group       0 Feb  4 14:54 directory/
    -rw-r--r--  0 tyrion group       0 Feb  4 14:54 directory/bar.txt
    -rw-r--r--  0 tyrion group       0 Feb  4 14:54 directory/foo.txt
