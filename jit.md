# JIT 立即編譯

程式位於 https://github.com/ccc-c/c6/blob/master/jit.c

## build & run

```
$ wsl
wsl> make clean
rm -f c6 genasm jit

wsl> make
gcc -w -g -m32 c6.c -o c6
gcc -w -g -m32 genasm.c -o genasm
gcc -w -g -m32 jit.c -o jit -ldl

wsl> ./jit_test.sh hello
Compile test/hello.c success!
Output: test/hello.vm
hello, world

wsl> ./jit_test.sh sum
Compile test/sum.c success!
Output: test/sum.vm
sum(10)=55

wsl> ./jit_test.sh fib
Compile test/fib.c success!
Output: test/fib.vm
f(7)=13
```

## c4x86

本程式修改自 https://github.com/EarlGray/c4/blob/master/c4x86.c

虛擬機如何翻譯為 x86 指令請參考 https://github.com/EarlGray/c4/blob/master/JIT.md

wsl run

```
wsl> sudo apt update
wsl> sudo apt install gcc-multilib
wsl> gcc -w -m32 c4x86.c -o c4x86 -ldl
wsl> ./c4x86 hello.c
hello, world
```