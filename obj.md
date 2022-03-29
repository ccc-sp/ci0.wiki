# 目的檔

## 格式

c6 的目的檔儲存的是虛擬機 vm6 的機器碼，其格式如下：

```
標頭段：
    entry:主程式進入點 
    code:程式段起始點 codeLen:程式段長度
    data:資料段起始點 dataLen:資料段長度
程式段：
    程式段內容 ...
資料段：
    資料段內容 ...
```

## 基本用法

```
$ ./c6 test/hello.c
hello, world
exit(0) cycle = 9
```

## 產生目的檔

```
$ ./c6 test/hello.c -o test/hello.o
Compile test/hello.c success!
Output: test/hello.o
```

## 列印目的檔

```
$ ./c6 -u test/hello.o
$ ./c6 -u test/hello.o
entry: 0xA50098
code: start=0xA50090 length=0xC
    1:A50098     ENT  0
    3:A500A8     ADDR 0:A900A0
    5:A500B8     PSH
    6:A500C0     PRTF
    7:A500C8     ADJ  1
    9:A500D8     IMM  0
    B:A500E8     LEV
    C:A500F0     LEA  0
data: start=0xA900A0 length=0x10
hello, world
```

## 執行目的檔

單純執行

```
$ ./c6 -r test/hello.o
hello, world
exit(0) cycle = 9
```

執行並印出過程

```
$ ./c6 -d -r test/hello.o
    1:A20098     ENT  0
    3:A200A8     ADDR 0:A600A0
    5:A200B8     PSH
    6:A200C0     PRTF
hello, world
    7:A200C8     ADJ  1
    9:A200D8     IMM  0
    B:A200E8     LEV
 27FFC:B60070     PSH
 27FFD:B60078     EXIT
exit(0) cycle = 9
```
