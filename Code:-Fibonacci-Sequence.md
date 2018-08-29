The Fibonacci sequence in cMips Assembly
```
addi  $1 $0 1     # a = 1
addi  $2 $0 0     # b = 0
loop:
    addi $3 $1 0  # c = a
    add $1 $1 $2  # a = a + b
    addi $2 $3 0  # b = c
jump loop         # jump to loop
```

c equivalent: 
```c
int a = 1;
int b = 0;
int c = 0;
while (true){
  c = a;
  a = a + b;
  b = c;
}
```

Binary:
```
0100000001000001
0100000010000000
0100001011000000
0000001010001000
0100011010000000
1011000000000010
```