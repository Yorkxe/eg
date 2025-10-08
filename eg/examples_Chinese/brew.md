# brew 套件管理器

列出所有 homebrew 已安裝的套件

    brew list


搜尋包含字串 ack 的可安裝包

    brew search ack


安裝 ack 套件

    brew install ack


更新 node 至最新版本

    brew upgrade node


查看所有已安裝的 node 版本

    brew info node


使用版本 0.10.20 而非目前的版本

    brew switch node 0.10.20



# 基本用法

`brew` 是 Homebrew 的指令，是 macOS 的套件管理器。他主要用來安裝套件或應用程式

    brew install <package>

搜尋包含特定字串的語句

    brew search <string>

# 安裝東西

Homebrew 的維護者整理了一份可以使用 `brew` 指令安裝的軟體清單。安裝特定套件的說明稱為公式 (formula)。
在安裝東西前，最好先執行 `update` 指令確保所有套件都為最新的板本。

    brew update


當你確定所有的套件都已經是最新的版本時，使用 `brew` 加上 `install` 搭配套件名稱即可安裝東西。
要知道 `node` 套件是否能夠使用 `brew` 安裝，首先搜尋 Homebrew 是否能夠安裝 `node`

    brew search node


Homebrew 會列印出所有符合的套件。 `node` 在其中，因此可以使用以下的指令安裝

    brew install node


在套件安裝好後，查看所有列印的注意事項。這些是套件的依賴項目。 Homebrew 能夠很好的幫你
處理這些事項，但有時你仍須自己處理這些事情



## 安裝做了哪些事情?

`brew install` 做了以下兩件事。首先，他會以某種方式將可執行檔安裝到你的裝置。
他可能會直接安裝可執行檔 (稱為 "bottle")，或他會從原始來源建置。其次，他會在你的路徑
中新增可執行檔的鏈結

預設情況下， `brew` 會將東西安裝到你的 Cellar 中。你可以使用以下指令找的你的 Cellar 位置

    brew --cellar


在你的 Cellar 中，程式是以名稱以及版本做儲存。以下指令會顯示 Homebrew 將 `node` 安裝在 Cellar的哪個地方

    $ brew --cellar node
    /usr/local/Cellar/node


在那個資料夾中包含安裝在你的裝置中 `node` 套件的其他版本

That folder contains other versions of the `node` package installed on your device:

    $ ls /usr/local/Cellar/node
    0.10.20/  0.10.36/  0.12.2_1/


當可執行檔能夠被使用，它存在 Cellar 上述其中一個資料夾中。 Homebrew 會在你的路徑建立
指向可執行檔以及其他相關文件的鏈結。這些鏈結依套件會有些差異，但他們通常位於 `$(brew --prefix)/bin`



# 鏈結

一個 keg 可以在不建立符號連結到路徑的情況下安裝。這提供了更多彈性，因為你可以基本上停用一個公式，而不需要手動管理路徑或刪除已安裝的可執行檔。

這會移除 `node` 的符號連結：

    brew unlink node


已安裝但未連結的公式稱為「僅限 keg」("keg only")。要建立到公式的符號連結，執行 `link` 指令。這會建立到 `node` 的符號連結：

    brew link node



# 第三方套件庫 (tap)

tap 是 Homebrew 提供的預設擴充清單。所有 tap 都以包含一個斜線的兩部分名稱描述。例如，`homebrew/versions` 是允許安裝特定軟體版本的公式清單。

這個命名慣例指向 Github 上的儲存庫，格式為：`<username>/homebrew-<name>`。因此 `homebrew/versions` 是 `homebrew/homebrew-versions` 的簡寫，tap 的來源可以在 Github 上找到：`https://github.com/homebrew/homebrew-versions`。

查看你的活動 tap：

    brew tap


啟用 `homebrew/versions` tap：

    brew tap homebrew/versions


停用 `homebrew/versions` tap：

    brew untap homebrew/versions


# 版本

單一公式的多個版本的 keg 可以同時存在於 Cellar 中。

查看 node 所有已安裝版本：

    brew info node

切換到 node 不同的已安裝版本：

    brew switch node 0.12.20


如果你想安裝舊版本的工具，你可能需要 `homebrew/versions` tap。如果你之前安裝了較新版本的工具，你需要先解除連結該版本。這一系列指令假設你已經安裝了版本高於 `010` 的 `node`，但想要安裝 `010`：

    $ brew tap homebrew/versions
    $ brew unlink node
    $ brew search node
    homebrew/versions/node010    homebrew/versions/node08   nodebrew
    hombrew/versions/node04      leafnode                   modenv
    homebrew/versions/node06     node
    $ brew install homebrew/versions/node010



# 應用程式套件 (Casks)

Cask 是可以使用 Homebrew 安裝的 `.app` 樣式應用程式。這是下載 `.dmg` 檔案並將圖示拖曳到 `Applications/` 目錄的替代方案。

安裝 `cask` 指令：

    brew install caskroom/cask/brew-cask


搜尋包含字串 `chrome` 的 cask：

    brew cask search chrome


安裝 `google-chrome` cask：

    brew cask install google-chrome


顯示 `cask` 說明：

    brew cask help



# 術語 (Terminology)

Homebrew 嚴格遵守與啤酒相關 (beer-related) 的術語可能會導致一些混淆。

## 公式 (Formula)

套件的定義。這是位於 `/usr/local/Library/Formula` 的 ruby 檔案。

`/usr/local/Libary/Formula`.


查看 `node` 的公式：

    less /usr/local/Library/Formula/node.rb

## 酒桶 (keg)

公式的安裝前綴。這也可以被認為是套件的特定版本。版本 `0.10.20` 的 `node` keg 可能是 `/usr/local/Cellar/node/0.10.20`。

這表示機器上有三個 `node` keg：

    $ ls /usr/local/Cellar/node
    0.10.20/  0.10.36/  0.12.2_1/

## 酒窖 (Cellar)

keg 安裝的地方。使用以下指令找到位置：

    brew --cellar

## 酒瓶 (Bottle)

可以解壓縮的二進位 keg。這些通常以 `.tar.gz` 結尾，在對特定套件執行 `brew info` 時稱為「從瓶子倒出」或「瓶裝」：

    brew info node

## 水龍頭 (Tap)

可用於擴展 Homebrew 預設清單的額外可選公式清單。

## 木桶 (Cask)

可以使用 Homebrew 安裝的 `.app` 樣式程式。

