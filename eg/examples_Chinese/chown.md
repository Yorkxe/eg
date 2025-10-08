# 變更擁有者

變更檔案擁有者

    sudo chown username file.txt


遞迴變更所有檔案的擁有者

    sudo chown -R username directory


同時變更檔案擁有者與群組

    sudo chown username:groupname file.txt


變更檔案群組

    sudo chown :groupname file.txt



# 基本用法

執行 `chown` 需有超級使用者權限，範例皆用 `sudo`，若本身是超級使用者可省略。

變更檔案擁有者：

    sudo chown <user> <file>


