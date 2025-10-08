# gcc C/C++ 編譯器

編譯 main.c (預設輸出名稱為 a.out)

    gcc main.c


將 main.c 編譯成預處理文件 main.o

    gcc main.c -o main.o


將 main.c 編譯並啟用所有警告

    gcc -Wall main.c


編譯 main.c 但不要運行連結器 (linker)

    gcc -c main.c


不要編譯，只運行連結器 (linker)

    gcc main.o


使用最大等級的優化進行編譯 (O 代表優化)

    gcc -O3 main.c


啟用大小優化進行編譯 (O 代表優化)

    gcc -Os main.c


將 main.c 彙編 (預設名稱為 main.s)

    gcc -S main.c



# 基本用法

使用 GNU 編譯器進行編譯

    gcc <file>



# 注意

將 `gcc` 替換成 `g++` 可以編譯 C++ 檔案。也能夠使用 `clang`、`clang++` 代替上述的編譯器，且指令完全相同
