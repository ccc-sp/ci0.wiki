# c6 編譯器的使用方式

## 用 gcc 編譯 c6

```
$ gcc -w c6.c -o c6
```

## 範例: hello.c

* https://github.com/ccc-c4/c6/blob/master/hello.c

```
$ ./c6 test/hello.c
hello, world
exit(0) cycle = 9

$ ./c6 -s test/hello.c // 加上 -s 參數可以印出組合語言
1: #include <stdio.h>
2:
3: int main()
4: {
5:   printf("hello, world\n");
    1:660098     ENT  0
    3:6600A8     ADDR 0:6A00A0
    5:6600B8     PSH
    6:6600C0     PRTF
    7:6600C8     ADJ  1
6:   return 0;
    9:6600D8     IMM  0
    B:6600E8     LEV
7: }
    C:6600F0     LEV

$ ./c6 -d test/hello.c // 加上 -d 參數可以印出執行過程
    1:660098     ENT  0
    3:6600A8     ADDR 0:6A00A0
    5:6600B8     PSH
    6:6600C0     PRTF
hello, world
    7:6600C8     ADJ  1
    9:6600D8     IMM  0
    B:6600E8     LEV
 BFFFC:C60070     PSH
 BFFFD:C60078     EXIT
exit(0) cycle = 9
```

## 範例: sum.c

* https://github.com/ccc-c/c6/blob/master/test/sum.c

```
$ ./c6 test/sum.c
sum(10)=55
exit(0) cycle = 303
$ ./c6 -s test/sum.c
1: #include <stdio.h>
2: 
3: // sum(n) = 1+2+...+n
4: int sum(int n) {
5:   int s;
6:   int i;
7:   s=0;
    1:660098     ENT  2
    3:6600A8     LEA  -1
    5:6600B8     PSH
    6:6600C0     IMM  0
    8:6600D0     SI
8:   i=1;
    9:6600D8     LEA  -2
    B:6600E8     PSH
    C:6600F0     IMM  1
    E:660100     SI
9:   while (i <= n) {
    F:660108     LEA  -2
   11:660118     LI
   12:660120     PSH
   13:660128     LEA  2
   15:660138     LI
   16:660140     LE
   17:660148     BZ  0?
10:     s = s + i;
   19:660158     LEA  -1
   1B:660168     PSH
   1C:660170     LEA  -1
   1E:660180     LI
   1F:660188     PSH
   20:660190     LEA  -2
   22:6601A0     LI
   23:6601A8     ADD
   24:6601B0     SI
11:     i ++;
   25:6601B8     LEA  -2
   27:6601C8     PSH
   28:6601D0     LI
   29:6601D8     PSH
   2A:6601E0     IMM  1
   2C:6601F0     ADD
   2D:6601F8     SI
   2E:660200     PSH
   2F:660208     IMM  1
   31:660218     SUB
12:   }
13:   return s;
   32:660220     JMP  F:660108
   34:660230     LEA  -1
   36:660240     LI
   37:660248     LEV
14: }
   38:660250     LEV
15:
16: int main() {
17:   printf("sum(10)=%d\n", sum(10));
   39:660258     ENT  0
   3B:660268     ADDR 0:6A00A0
   3D:660278     PSH
   3E:660280     IMM  10
   40:660290     PSH
   41:660298     JSR  1:660098
   43:6602A8     ADJ  1
   45:6602B8     PSH
   46:6602C0     PRTF
   47:6602C8     ADJ  2
18:   return 0;
   49:6602D8     IMM  0
   4B:6602E8     LEV
19: }
   4C:6602F0     LEV
```

## 範例: fib.c

* https://github.com/ccc-c/c6/blob/master/test/fib.c

```
$ ./c6 test/fib.c
f(7)=13
exit(8) cycle = 920

$ ./c6 -s test/fib.c
1: #include <stdio.h>
2: 
3: int f(int n) {
4:   if (n<=0) return 0;
    1:930098     ENT  0
    3:9300A8     LEA  2
    5:9300B8     LI
    6:9300C0     PSH
    7:9300C8     IMM  0
    9:9300D8     LE
    A:9300E0     BZ  0?
    C:9300F0     IMM  0
    E:930100     LEV
5:   if (n==1) return 1;
    F:930108     LEA  2
   11:930118     LI
   12:930120     PSH
   13:930128     IMM  1
   15:930138     EQ
   16:930140     BZ  0?
   18:930150     IMM  1
   1A:930160     LEV
6:   return f(n-1) + f(n-2);
   1B:930168     LEA  2
   1D:930178     LI
   1E:930180     PSH
   1F:930188     IMM  1
   21:930198     SUB
   22:9301A0     PSH
   23:9301A8     JSR  1:930098
   25:9301B8     ADJ  1
   27:9301C8     PSH
   28:9301D0     LEA  2
   2A:9301E0     LI
   2B:9301E8     PSH
   2C:9301F0     IMM  2
   2E:930200     SUB
   2F:930208     PSH
   30:930210     JSR  1:930098
   32:930220     ADJ  1
   34:930230     ADD
   35:930238     LEV
7: }
   36:930240     LEV
8:
9: int main() {
10:   printf("f(7)=%d\n", f(7));
   37:930248     ENT  0
   39:930258     ADDR 0:9700A0
   3B:930268     PSH
   3C:930270     IMM  7
   3E:930280     PSH
   3F:930288     JSR  1:930098
   41:930298     ADJ  1
   43:9302A8     PSH
   44:9302B0     PRTF
   45:9302B8     ADJ  2
11: }
   47:9302C8     LEV
```