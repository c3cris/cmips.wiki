cMips:
```
jump start
set_stack:
  shw $2 $sp 1
  addiu $sp $2 0
  jr $ra

start:
  addiu $sp $0 20 # get arbitrary stack pointer

  addiu $1 $0 29 # set up a circular linked list with 4 nodes 
  shw $1 $sp 0
  addiu $2 $sp 37
  jal set_stack

  addiu $1 $0 30
  shw $1 $sp 0
  addiu $2 $sp 27
  jal set_stack

  addiu $1 $0 7
  shw $1 $sp 0
  addiu $2 $sp 19
  jal set_stack

  addiu $1 $0 3
  shw $1 $sp 0
  addiu $2 $0 20
  jal set_stack



  addiu $1 $0 0 # clear vars
  addiu $2 $0 0

  lhw $1 $sp 0  #traverse and load from linked list
  lhw $sp $sp 1
  lhw $2 $sp 0
  lhw $sp $sp 1
  lhw $3 $sp 0
  lhw $sp $sp 1
  lhw $4 $sp 0
  lhw $sp $sp 1




```

Binary:
```
1011000000000100 JUMP 4
1010110010000001 SHW 1
0101010110000000 ADDIU 0
0001111000000111 JR
0101000110010100 ADDIU 20
0101000001011101 ADDIU 29
1010110001000000 SHW 0
0101110010100101 ADDIU 37
1100000000000001 JAL 1
0101000001011110 ADDIU 30
1010110001000000 SHW 0
0101110010011011 ADDIU 27
1100000000000001 JAL 1
0101000001000111 ADDIU 7
1010110001000000 SHW 0
0101110010010011 ADDIU 19
1100000000000001 JAL 1
0101000001000011 ADDIU 3
1010110001000000 SHW 0
0101000010010100 ADDIU 20
1100000000000001 JAL 1
0101000001000000 ADDIU 0
0101000010000000 ADDIU 0
1001110001000000 LHW 0
1001110110000001 LHW 1
1001110010000000 LHW 0
1001110110000001 LHW 1
1001110011000000 LHW 0
1001110110000001 LHW 1
1001110100000000 LHW 0
1001110110000001 LHW 1
```

Screenshot:
![Checkered](https://raw.githubusercontent.com/c3cris/cmips/master/docs/images/linked_list.PNG)

