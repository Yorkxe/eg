# 系統呼叫追蹤

追蹤指令的系統呼叫並追蹤子程序

    strace -f ls



# 基本用法

追蹤指令的系統呼叫：

    strace <command>


查看運行中程序的系統呼叫

    strace -p <pid>

僅查看 `network` 類型的系統呼叫（和/或 `file`、`stat`、`process`或任何特定的系統調用，以逗號分隔）：

    strace -e trace=%network <command>


僅查看存取特定路徑的系統呼叫

    strace -P <path> <command>


將預設預覽字串大小增加至 256

    strace -s 256 <command>


顯示時間戳

    strace -t <command>


顯示系統呼叫花費的時間

    strace -T <command>


只顯示系統呼叫 (等價於 `-c`)

    strace --summary-only <command>


附加到 ID 為 1234 的正在運行的進程（`-p 1234`），追蹤子進程（`-f`），列印 256 個字串字元（`-s 256`），並顯示呼叫所花費的時間（`-T`）：

    $ strace -f -s 256 -p <pid> -T


執行指令 `echo "hi"`，追蹤子程序（`-f`），印出 256 個字串字元（`-s 256`），並顯示呼叫所花費的時間（`-T`）：

    $ strace -f -s 256 -T echo "hi"
    execve("/usr/bin/echo", ["echo", "hi"], 0x7fff519c2db8 /* 57 vars */) = 0 <0.003416>
    brk(NULL)                               = 0x561667bc7000 <0.000013>
    arch_prctl(0x3001 /* ARCH_??? */, 0x7ffd1ca4cec0) = -1 EINVAL (Invalid argument) <0.000012>
    access("/etc/ld.so.preload", R_OK)      = -1 ENOENT (No such file or directory) <0.000023>
    openat(AT_FDCWD, "/etc/ld.so.cache", O_RDONLY|O_CLOEXEC) = 3 <0.000046>
    fstat(3, {st_mode=S_IFREG|0644, st_size=237628, ...}) = 0 <0.000015>
    mmap(NULL, 237628, PROT_READ, MAP_PRIVATE, 3, 0) = 0x7f42a29f9000 <0.000017>
    close(3)                                = 0 <0.000012>
    [...]
