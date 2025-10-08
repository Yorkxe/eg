# git 版本控制

從遠端 origin 的 master 分支拉取變更到本地端

    git pull origin master


修改上一個 commit

    git commit --amend


顯示所有分支，當前分支以星號標示

    git branch


捨棄所有變更並回到最後一次 commit

    git reset --hard HEAD


取消 foo.py 的暫存變更

    git reset path/to/foo.py


顯示 bar.java 於 e8883f 版本的內容

    git show e8883f:path/to/bar.java


顯示 baz.go 在 affbc 與 6d680 之間的差異

    git diff affbc 6d680 -- path/to/baz.go


推送所有分支到 origin

    git push origin --all


顯示所有遠端

    git remote -v


切換到 bugfix 分支

    git checkout bugfix


檢視提交紀錄

    git log



# 基本用法

執行指令：

    git <command>


查看指令的手冊頁面：

    git help <command>


`git` 很複雜。它有許多類似動詞的指令來控制 `git` 儲存庫和檔案。範例在指令和特定情境的章節中顯示。



# add 新增

`add` 用於讓 git 知道檔案和變更。

新增 `foo.py`：

    git add foo.py


新增儲存庫中的所有變更（`-A`），必要時進行新增、修改和移除：

    git add -A



# branch 分支

顯示所有本地分支，當前分支以 `*` 標示：

    git branch


顯示所有遠端（`-r`）分支：

    git branch -r


顯示所有（`-a`）分支，包括遠端分支：

    git branch -a


刪除（`-d`）名為 `dead` 的分支：

    git branch -d dead


顯示本地分支的詳細（`-v`）資訊：

    git branch -v


重新命名或移動（`-m`）當前分支為 `newname`：

    git branch -m newname


重新命名或移動（`-m`）分支 `oldname` 為 `newname`：

    git branch -m oldname newname

## 遠端追蹤分支

追蹤分支是與遠端分支關聯的分支。如果分支正在追蹤，則遠端和本地分支之間的差異會透過類似 `git status` 的指令顯示。可以使用 `-u` 或等效的 `--set-upstream-to` 標誌讓分支追蹤特定的遠端。

此指令會讓當前分支追蹤名為 `origin` 遠端的 `trackme` 分支：

    git branch -u origin/trackme



# checkout 切換

`checkout` 用於在分支之間切換。

切換到 `master` 分支：

    git checkout master


建立新分支（`-b`）名為 `bugfix` 並切換到它：

    git checkout -b bugfix

## 切換到遠端分支

切換到遠端分支較為複雜。首先必須確保本地儲存庫已使用 `git fetch` 下載遠端分支。此時可以使用 `remote-name/branch-name` 語法來引用分支。建立名為 `rem-feature` 的新分支，從名為 `origin` 遠端的 `feature` 分支開始的完整指令序列如下：

    git fetch
    git checkout -b rem-feature origin/feature



# clean 清理

`clean` 用於從儲存庫中刪除或清除未追蹤的檔案和目錄。

顯示但不刪除（`--dry-run`）呼叫 `clean` 指令時會被刪除的檔案：

    git clean -fd --dry-run


強制（`-f`）標誌用於強制刪除檔案，`-d` 表示也應該刪除目錄。注意這是不可逆的，應該謹慎使用，通常在使用 `--dry-run` 後標誌查看會發生什麼之後：

    git clean -f -d



# clone 複製

`clone` 用於複製儲存庫，特別是從遠端位置。

將 `eg` 儲存庫複製到當前目錄：

    git clone git@github.com:srsudar/eg.git


將 `eg` 儲存庫複製到名為 `mydir` 的新目錄：

    git clone https://github.com/srsudar/eg.git mydir



# commit 提交

提交已暫存的變更：

    git commit


使用訊息「Update readme」提交已暫存的變更（`-m "Update readme"`）：

    git commit -m "Update readme"


更新最後一個提交（`--amend`）。編輯器會開啟讓你有機會編輯提交訊息。已暫存的變更會與上一個提交的變更合併：

    git commit --amend



# config 設定

`config` 用於顯示和設定組態變數。`--global` 指令用於引用全域變數，`--local` 引用特定儲存庫版本。沒有最終參數時會顯示變數。新增最終參數會將值設定為該變數。

顯示使用者的全域（`--global`）名稱（`user.name`）：

    git config --global user.name


將使用者的全域（`--global`）名稱（`user.name`）設定為 Tyrion Lannister：

    git config --global user.name "Tyrion Lannister"


列出（`--list`）所有全域（`--global`）變數：

    git config --list --global



# diff 差異

顯示工作樹中的差異：

    git diff


顯示透過 `git add` 新增到索引的差異：

    git diff --cached


顯示檔案 `baz.go` 在提交 `affbc` 和 `6d680` 之間的差異：

    git diff affbc 6d680 -- path/to/baz.go


顯示提交 `6d680` 上的 `foo.txt` 和提交 `af8cea` 上的 `bar.txt` 之間的差異：

    git diff 6d680:path/to/foo.txt af8cea:path/to/bar.txt



# pull 拉取

`pull` 用於從遠端儲存庫取得變更並合併到本地儲存庫。它大致等同於執行 `git fetch` 取得變更，然後執行 `git merge` 將這些變更合併到本地提交歷史中。

從 `origin` 的 `mybranch` 分支取得變更並合併到當前分支：

    git pull origin mybranch



# push 推送

`push` 用於將變更傳送到遠端位置。在這些範例中，遠端的名稱總是 `origin`。這會將本地 `master` 分支的變更推送到 `origin` 的 `master` 分支：

    git push origin master


所有分支都可以使用 `--all` 標誌推送：

    git push --all origin


所有標籤都可以使用 `--tags` 標誌推送：

    git push --tags origin


變更也可以從一個分支推送到名稱不同的分支。這會將本地 `pushme` 分支的變更推送到 `origin` 的遠端 `accept` 分支：

    git push origin pushme:accept


刪除 `origin` 的遠端分支 `oldbranch`：

    git push --delete oldbranch


第一次將名為 `feature` 的本地分支推送到 `origin`，設定追蹤（`-u`）以確保差異會透過 `git status` 等指令顯示：

    git push -u origin feature



# reset 重設

`reset` 將 `HEAD` 移動到不同的提交，有效地還原或撤銷提交。提交本身保持完整，仍可以用 `git reflog` 查看。

將 `HEAD` 恢復到第三個最近的提交（`HEAD~2`），更新工作樹使其與該提交相同（`--hard`）：

    git reset --hard HEAD~2


將 `HEAD` 恢復到第三個最近的提交（`HEAD~2`），將到該點的所有變更保留在暫存區和工作樹中（`--soft`）：

    git reset --soft HEAD~2



# stash 暫存

`stash` 用於移除但儲存工作目錄的變更。暫存使用 `stash@{0}` 語法引用，其中 `stash@{0}` 是最近的暫存。注意某些 shell，包括 zsh，需要將暫存轉義為類似 `stash\@\{0\}` 的形式。

顯示所有暫存：

    git stash list


套用最近的暫存：

    git stash apply


套用第二個最近的暫存（`stash@{1}`）：

    git stash apply stash@{1}


刪除（`drop`）第三個最近的暫存（`stash@{2}`）：

    git stash drop stash@{2}



# submodule 子模組

子模組是儲存庫中的 git 儲存庫。如果需要在自己的儲存庫中包含另一個 git 儲存庫的程式碼，你會經常使用它們。

第一次新增子模組很簡單，使用 `git submodule add`。此範例在當前目錄中新增 `eg` 儲存庫作為子模組：

    git submodule add git@github.com:srsudar/eg.git


如果要複製包含子模組的儲存庫，需要執行兩個指令以確保子模組是最新的（`update`）和已初始化的（`--init`）。`--recursive` 標誌也用於確保所有層級的子模組也被初始化：

    git submodule update --init --recursive


刪除子模組並不簡單。最新版本的 git 有一個 `deinit` 指令可以傳遞給 `submodule`，但不幸的是它會在 git 組態檔中留下子模組的引用。要完全刪除子模組，執行這一系列指令從大部分組態檔中移除子模組（`deinit`），刪除本地目錄（`git rm`），並移除子模組的最後引用（`rm -rf`）。這假設名為 `eg` 的子模組在儲存庫的頂層，且當前工作目錄包含 `.git` 目錄：

    git submodule deinit eg
    git rm eg
    rm -rf .git/submodules/eg



# tag 標籤

`tag` 用於標記特定的提交。與分支不同，標籤不會隨著額外的提交而移動。標籤有兩種類型，註解式或基本式。一般來說應該使用註解式標籤，因為它們作為完整物件運作，可以包含有用的資訊，如訊息和提交者的名稱。

列出（`--list`）所有標籤：

    git tag --list


建立註解式標籤時會開啟編輯器撰寫標籤訊息。此指令建立指向當前提交的註解式（`-a`）標籤 `v1.0`：

    git tag -a v1.0


建立指向雜湊為 `u76a7s` 提交的註解式（`-a`）標籤 `v2.0`：

    git tag -a v2.0 u76a6s


刪除（`-d`）標籤 `badtag`：

    git tag -d badtag


標籤必須使用 `push` 的 `--tags` 標誌單獨推送：

    git push origin --tags



# 恢復已刪除的檔案

已提交的檔案即使後來被刪除也可以恢復。這會恢復在本地刪除但在 `HEAD` 提交中仍存在的檔案：

    git checkout HEAD path/to/file.txt


這會切換出在任意數量的提交之前被刪除但在雜湊為 `ef8bca` 的提交中存在的檔案：

    git checkout ef8bca path/to/file.txt


如果檔案在未知時間被刪除，必須先找到刪除它的提交。第一個指令（`git rev-list`）會輸出單一提交的雜湊（`-n 1`），從 `HEAD` 開始，影響檔案 `path/to/file.txt`。在此範例中雜湊是 `af8abe`。由於此提交刪除了檔案，父提交（`af8abe^`）是檔案完整的最後一個提交。使用 `checkout` 在該版本恢復檔案：

    $ git rev-list -n 1 HEAD -- path/to/file.txt
    af8abe
    $ git checkout af8abe^ -- path/to/file.txt



# 合併提交

有幾種方法可以合併或壓縮提交。使用 `git reset` 的選項可能是最簡單理解的，但每種都可以用來完成同樣的事情。

所有這些範例顯示如何將前三個提交合併為單一提交。假設 `git status` 沒有顯示變更。回想 `HEAD~3` 指向第四個最近的提交，因為 `HEAD` 等同於 `HEAD~0`。

## 使用 reset

你可以使用 `reset` 簡單地合併提交。第一個指令會將 `HEAD` 移動到第四個最近的提交（`HEAD~3`），保持所有已做的變更完整（`--soft`）。工作樹不會與 `git reset` 指令之前有所不同，所有變更會被暫存，就像它們一次性做出的一樣。`git commit` 會提交這些變更：

    git reset --soft HEAD~3
    git commit

## 使用 merge

提交也可以使用 `merge` 和 `--squash` 指令合併。此指令會將分支 `squashme` 合併到當前分支。但是，不會提交任何變更。每個變更都會被暫存並準備被提交：

    git merge --squash mergeme


此時，呼叫 `git commit` 會準備包含先前提交雜湊和訊息的詳細提交訊息。

## 使用 rebase

最後，你也可以使用 `rebase` 指令和 `-i` 或 `--interactive` 標誌來完成這個。此指令會開始互動式（`-i`）重定基底，從所有比 `HEAD~4` 指向的提交更近的提交開始。編輯器會開啟並說明如何編輯重定基底腳本。順序是從最舊到最新，與 `git log` 相反，應該被認為是從上到下套用的。開啟時，儲存腳本會重播提交歷史而不改變。將 `pick` 改為 `squash` 會將提交中的編輯與前一個提交合併。

這會從倒數第五個提交（`HEAD~4`）開始互動式（`-i`）重定基底：

    rebase -i HEAD~4


編輯腳本如下並儲存會讓提交合併到第一個提交。注意第一個指令是 `pick`：

    pick hash1
    squash hash2
    squash hash3
    squash hash4



# 撤銷提交

如同 git 中的幾乎所有事情，有幾種方法可以撤銷提交。

如果只需要更改提交訊息，可以使用帶有 `--amend` 標誌的 commit 指令：

    git commit --amend


如果要完全丟棄提交，回到前一個提交的狀態，使用帶有 `--hard` 標誌的 `reset`，它會將工作樹更新到目標提交的狀態。在此情況下我們使用 `HEAD~1` 表示倒數第二個提交：

    git reset --hard HEAD~1


如果要保留最後一個提交中的大部分變更，只做一些變更，使用帶有 `--soft` 標誌的 `reset`，它會將變更暫存：

    git reset --soft HEAD~1


簡單地呼叫不帶標誌的 `reset` 會將變更保留在工作樹中而不暫存它們：

    git reset HEAD~1



# 捨棄未暫存的變更

如果有想要保留的已暫存變更，只想捨棄未暫存的變更，不能使用 `reset`。相反需要兩個指令。第一個會刪除未追蹤的檔案（`git clean -f`）和目錄（`-d`）。第二個會切換到當前分支在當前目錄（`.`）中所有檔案的版本：

    git clean -d -f
    git checkout -- .


記住你應該考慮先使用 `--dry-run` 標誌執行 `git clean`，以確保不會不可逆地刪除不想刪除的東西。



# 初始化儲存庫

`git init` 用於建立儲存庫。當第一次初始化儲存庫時，這一系列指令很常見。它初始化儲存庫（`git init`），新增現有檔案（`git add`），提交此變更（`git commit`），新增遠端儲存庫（`git remote`），並將 `master` 分支推送到此儲存庫（`git push`）：

    git init
    git add README.md
    git commit -m "first commit"
    git remote add origin https://github.com/me/myrepo.git
    git push -u origin master
