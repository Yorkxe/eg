# 網路下載工具

從網路下載檔案

    wget http://example.com/file.txt


下載並另存檔名

    wget -O newname.txt http://example.com/file.txt


背景下載檔案

    wget -b http://example.com/file.txt


遞迴下載整個網站

    wget -r http://example.com/



# 基本用法

從網路下載檔案：

    wget <url>



# 下載網站以供離線檢視

有許多方式使用 `wget` 下載網站以供離線查看。
其中一種更強大的方法是結合使用 `-EHkKp` 標誌。
雖然指令比較冗長，但 `wget` 手冊推薦使用此指令。
請注意，這只會使頂級頁面適合離線查看，而不是它連結到的所有頁面。
它會將動態產生的頁面（例如 .asp 或 .php）轉換為 HTML（`-E`），允許請求存取多個主機以滿足資源需求（`-H`），
將資源連結轉換為適合本地檢視的路徑（`-k`），如果執行了轉換，則建立帶有 .orig 後綴的檔案（`-K`），並取得嵌入的資源（`-p`）

    wget -EHkKp http://www.example.com


要使整個網站可離線查看，請添加 `-m` 標誌，該標誌代表鏡像，允許無限深度遞歸。
如果允許跨主機（`-H`），則可能會產生大量請求。應始終謹慎使用。
這將以適合離線查看（`-EkKp`）的方式下載整個網站（`-m`），而不會跨主機：

    wget -EkKpm http://www.example.com


`wget` 會盡力遵守 `/robots.txt` 的規則，這可能會導致某些資源無法下載。
以下命令將忽略 `/robots.txt`（`-e robots=off`），並可能下載更完整的頁面：

    wget -EHkKp -e robots=off http://www.example.com


此類命令可能會發出大量請求，從而影響伺服器。
此命令將在請求之間平均等待 20 秒（`--wait=10`），並將頻寬使用量限制為 15k（`--limit-rate=15k`）

    wget -EHkKp --wait=10 --limit-rate=15k http://www.example.com



# 檢查網站

查看某個網站是否存在於 URL，但不下載 (`--spider`)

    wget --spider http://www.example.com/index.html


透過遞歸追蹤頁面上的所有連結（`-r`），尋找網站上任何位置的斷開連結（`-spider`）：

    wget -r --spider http://www.example.com


將 Cookie 儲存到檔案 (`--save-cookies cookies.txt`) 並儲存會話 Cookie (`--keep-session-cookies`)

    wget --save-cookies cookies.txt --keep-session-cookies www.google.com

