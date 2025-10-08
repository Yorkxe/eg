# 套用修補檔

套用含 unified context 的 unified.patch 到指定檔案

    patch <unified.patch


套用不含 unified context 的 default.patch 到 a.txt

    patch a.txt <default.patch


用 unified.patch 內的完整路徑尋找要修補的檔案

    patch -p0 <unified.patch



# 基本用法

套用含 unified context 的修補檔：

    patch <<patchfile>


套用不含 unified context 的修補檔：

    patch file-to-patch.txt <<patchfile>


使用 `eg diff` 查看更多有關統一上下文 (unified context) 的討論



# 修補檔位置說明

預設情況下，統一上下文指定的檔案被假定位於目前目錄中。
但是，統一上下文中指定的檔案可以包含更具體的路徑資訊。
`patch` 可以透過使用 `-p` 命令來考慮這一點，該命令允許您將修補檔儲存在不同的位置。

`-p` 指令接受一個數值。
它會修改檔案的搜尋路徑，透過從修補檔的路徑中盡可能刪除斜線來刪除前導字串。
如果值為 0，則 `patch` 將使用整個路徑，而不是在當前目錄中尋找。

如果補丁檔案中的檔案名稱是 `/absolute/path/to/repo/file.txt`，則此命令將使 `patch` 通過移除無前綴字串（`-p0`）來使用完整路徑尋找檔案：

    patch -p0 <unified.patch


如果補丁檔案位於 `repo/` 目錄的兄弟目錄中，則需要刪除 4 個斜杠(`-p4`)，以使 `patch` 指向位於 `repo/file.txt` 中的檔案：

    patch -p4 <unified.patch


