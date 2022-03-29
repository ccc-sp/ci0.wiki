# 簡介 -- ci0 編譯器框架

[ci0 編譯器框架](https://github.com/ccc-sp/ci0/) 是由 [c6](https://github.com/ccc-c/c6/) 模組化而來的，提供《 lex /compiler / jit / obj / vm 》等模組，方便您學習如何創造新的程式語言與編譯器。

[c6 編譯器](https://github.com/ccc-c/c6/) 是陳鍾誠修改自 [c4](https://github.com/rswier/c4) 的衍生作品。

[c4](https://github.com/rswier/c4) 是 [Robert Swierczek](https://github.com/rswier/) 寫的一個小型 C 語言編譯器，全部 527 行的原始碼都在 [c4.c](https://github.com/rswier/c4/blob/master/c4.c) 裏 。

c4 編譯完成後，會產生一種《機器碼》放在記憶體內，然後 [虛擬機](vm) 會立刻執行該機器碼。

在 c4 的基礎上，我們建構了 c6，加入了以下功能：

1. 為程式碼加入中文註解
2. 模組化，將虛擬機 vm 獨立出來
3. 加入目的檔
    * 可以用 -o 儲存目的檔
    * 可以用 -u 印出與 -r 執行目的檔
4. 延伸虛擬機
    * 加入 WRIT 指令做檔案寫入
    * 將字串 ADDR 從 IMM 獨立區分出來 (才能用不同格式列印，也比較好懂)

以下是 c6 編譯器的用法，可以進行《自我編譯》:

```
$ gcc c6.c -o c6

$ ./c6 test/hello.c
hello, world
exit(0) cycle = 9

$ ./c6 c6.c test/hello.c
hello, world
exit(0) cycle = 9    
exit(0) cycle = 28793
```

c6 在 Windows / Linux / MAC 中都可以執行，使用的精簡過的 C 語言語法！

您也可以閱讀 [更詳細的用法](usage) 以進一步學習 c6，或者直接閱讀我 [加過中文註解的原始碼](https://github.com/ccc-c/c6/blob/master/c6.c) 。
