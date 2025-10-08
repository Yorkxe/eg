# eg

查看 find 範例指令

    eg find


關閉彩色輸出

    eg --no-color find


列出所有可用指令

    eg --list


指定 egrc 設定檔顯示範例

    eg -f=/path/to/egrc find


指定自訂範例目錄

    eg -c=/path/to/custom/examples_dir find


用 less -R 開啟分頁顯示輸出

    eg --pager-cmd='less -R' find


# 基本用法

顯示某指令的範例：

    eg <command>



# 設定檔

`eg` 可以使用 rc 檔配置。按照慣例，可以在 `~/.egrc` 找到。支援的部分包括 `eg-config`、`color`、`substitutions`。

`examples-dir` 是 `eg` 尋找預設範例的地方。預設情況下安裝後即可獲得不須額外的配置。
`custom-dir` 是指定使用範例的資料夾。若 `custom-dir` 目錄中包含 `awk.md` 在使用 `eg awk` 指令後會在新分頁開啟此檔案
將在呼叫 `eg awk` 時在預設範例之前進行分頁

可以在 `color` 自訂顏色。重置選項用於關閉彩色輸出。普通用戶
無需更改其預設值 `\x1b[0m`，因為該選項會刪除所有格式。

可以在 `[substitutions]` 指定基於正規表示式的替換。
它們必須遵循基於列表的語法命名，該語法將使用 Python 的 `re` 模組應用：`[pattern, replacement, is_multiline]`。

這 3 種格式依下列順序套用: 顏色 (color)、 壓縮 (squeeze)、替換 (substitutions)

以下是使用每個配置的合法 egrc

    [eg-config]
    # 以 # 開頭的行會被視為註解
    examples-dir = /path/to/examples/dir
    custom-dir = /path/to/custom/dir
    color = true
    squeeze = true
    pager-cmd = 'less -R'

    [color]
    pound = '\x1b[30m\x1b[1m'
    heading = '\x1b[38;5;172m'
    code = '\x1b[32m\x1b[1m'
    prompt = '\x1b[36m\x1b[1m'
    backticks = '\x1b[34m\x1b[1m'
    pound_reset = '\x1b[0m'
    heading_reset = '\x1b[0m'
    code_reset = '\x1b[0m'
    prompt_reset = '\x1b[0m'
    backticks_reset = '\x1b[0m'

    [substitutions]
    # 這會移除所有四格的縮排
    remove-indents = ['^    ', '', True]


