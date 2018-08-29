cMips:
```
start:
  addiu $1 $0 0  # x
  addiu $2 $0 0  # y
  addiu $3 $0 12 # xmax
  addiu $4 $0 12 # ymax
  jal drawrow    # function draw row 
  addi $1 $0 1   # reset x to 1
  addi $2 $2 1   # add 1 to y, next row
  jal drawrow    # function draw row 
  addi $1 $0 0   # reset x to 0
  addi $2 $2 1   # add 1 to y, next row
  slt $6 $4 $2   # check if ymax is less then y and store 1/0 in $6
  beq $6 $0 8    # branch 8 instructions back if $6 is 0
  jump end       # clean up
drawrow:
  sys $1 $2 1    # draw pixel at x, y
  addi $1 $1 2   # add 2 to x, go 2 pixels to the right
  slt $5 $3 $1   # check if xmax is less than x
  beq $5 $0 4    # if xmax is not less than x jump back 4 instructions 
  jr $ra         # return to last address
end:
  sys $0 $0 2    # clear screen
  jump start     # start over
```
Binary:
```
0101000001000000
0101000010000000
0101000011001100
0101000100001100
1100000000001101
0100000001000001
0100010010000001
1100000000001101
0100000001000000
0100010010000001
0001100010110101
1101000110001000
1011000000010010
1111010001000001
0100001001000010
0001011001101101
1101000101000100
0001111000000111
1111000000000010
1011000000000000
```

Screenshot:
![Checkered](https://raw.githubusercontent.com/c3cris/cmips/master/docs/images/checkered_draw.png)

