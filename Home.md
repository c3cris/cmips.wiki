Welcome to the cmips wiki!

cMips is a 16 bit IS and highly inspired by Mips. When I designed this I gave myself lot's of room for creativity and experimentation rather then a strict implementation of Mips.

cMips has 3 types of instruction formats R, I and J in 16 bit:

| Type | 15-12 | 11-9 | 8-6 | 5-3 | 2-0 |
|------|-------|------|-----|-----|-----|
| R    | op    | r1   | r2  | r3  | f   |
| I    | op    | r1   | r2  | #   | #   |
| J    | op    | #    | #   | #   | #   |

op = op code of the instruction  
r1 = register 1 bit | source reg  
r2 = register 2 bit | target/source  
r3 = register 3 bit | destination in R type  
\# = immediate bit 


| Type | Command |    | 1 | 2 | 3 | 4 | 5    | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 |
|------|---------|----|---|---|---|---|------|---|---|---|---|----|----|----|----|----|----|----|
| R    | ADD     | 0  |   |   |   |   |      |   |   |   |   |    |    |    |    |    |    |    |
| R    | SUB     | 0  |   |   |   |   |      |   |   |   |   |    |    |    |    |    |    | 1  |
| R    | ADDU    | 0  |   |   |   |   |      |   |   |   |   |    |    |    |    |    | 1  |    |
| R    | SUBU    | 0  |   |   |   |   |      |   |   |   |   |    |    |    |    |    | 1  | 1  |
| R    | AND     | 0  |   |   |   |   |      |   |   |   |   |    |    |    |    | 1  |    |    |
| R    | OR      | 0  |   |   |   |   |      |   |   |   |   |    |    |    |    | 1  |    | 1  |
| R    | NOR     | 0  |   |   |   |   |      |   |   |   |   |    |    |    |    | 1  | 1  |    |
| R    | XOR     | 0  |   |   |   |   |      |   |   |   |   |    |    |    |    | 1  | 1  | 1  |
| R    | SLL     | 1  |   |   |   | 1 |      |   |   |   |   |    |    |    |    |    |    |    |
| R    | SRL     | 1  |   |   |   | 1 |      |   |   |   |   |    |    |    |    |    |    | 1  |
| R    | SRA     | 1  |   |   |   | 1 |      |   |   |   |   |    |    |    |    |    | 1  |    |
| R    | SLLR    | 1  |   |   |   | 1 |      |   |   |   |   |    |    |    |    |    |    |    |
| R    | SRLR    | 1  |   |   |   | 1 |      |   |   |   |   |    |    |    |    |    |    |    |
| R    | SLT     | 1  |   |   |   | 1 |      |   |   |   |   |    |    |    |    |    |    |    |
| R    | SLTU    | 1  |   |   |   | 1 |      |   |   |   |   |    |    |    |    |    |    |    |
| R    | JR      | 1  |   |   |   | 1 |      |   |   |   |   |    |    |    |    |    |    |    |
| R    | MULT    | 2  |   |   | 1 |   |      |   |   |   |   |    |    |    |    |    |    |    |
| R    | MULTU   | 2  |   |   | 1 |   |      |   |   |   |   |    |    |    |    |    |    | 1  |
| R    | DIV     | 2  |   |   | 1 |   |      |   |   |   |   |    |    |    |    |    | 1  |    |
| R    | DIVU    | 2  |   |   | 1 |   |      |   |   |   |   |    |    |    |    |    | 1  | 1  |
| R    | MFHI    | 2  |   |   | 1 |   |      |   |   |   |   |    |    |    |    | 1  |    |    |
| R    | MFLO    | 2  |   |   | 1 |   |      |   |   |   |   |    |    |    |    | 1  |    | 1  |
| R    |         | 2  |   |   | 1 |   |      |   |   |   |   |    |    |    |    | 1  | 1  |    |
| R    |         | 2  |   |   | 1 |   |      |   |   |   |   |    |    |    |    | 1  | 1  | 1  |
| R    |         | 3  |   |   | 1 | 1 |      |   |   |   |   |    |    |    |    |    |    |    |
| R    |         | 3  |   |   | 1 | 1 |      |   |   |   |   |    |    |    |    |    |    | 1  |
| R    |         | 3  |   |   | 1 | 1 |      |   |   |   |   |    |    |    |    |    | 1  |    |
| R    |         | 3  |   |   | 1 | 1 |      |   |   |   |   |    |    |    |    |    | 1  | 1  |
| R    |         | 3  |   |   | 1 | 1 |      |   |   |   |   |    |    |    |    | 1  |    |    |
| R    |         | 3  |   |   | 1 | 1 |      |   |   |   |   |    |    |    |    | 1  |    | 1  |
| R    |         | 3  |   |   | 1 | 1 |      |   |   |   |   |    |    |    |    | 1  | 1  |    |
| R    |         | 3  |   |   | 1 | 1 |      |   |   |   |   |    |    |    |    | 1  | 1  | 1  |
| I    | ADDI    | 4  |   | 1 |   |   |      |   |   |   |   |    | 64 | -  | -  | -  | -  | -  |
| I    | ADDIU   | 5  |   | 1 |   | 1 |      |   |   |   |   |    | 64 | -  | -  | -  | -  | -  |
| I    | SUBIU   | 6  |   | 1 | 1 |   |      |   |   |   |   |    | 64 | -  | -  | -  | -  | -  |
| I    | SLTI    | 7  |   | 1 | 1 | 1 |      |   |   |   |   |    | 64 | -  | -  | -  | -  | -  |
| I    | SLTIU   | 8  | 1 |   |   |   |      |   |   |   |   |    | 64 | -  | -  | -  | -  | -  |
| I    | LHW     | 9  | 1 |   |   | 1 |      |   |   |   |   |    | 64 | -  | -  | -  | -  | -  |
| I    | SHW     | 10 | 1 |   | 1 |   |      |   |   |   |   |    | 64 | -  | -  | -  | -  | -  |
| J    | J       | 11 | 1 |   | 1 | 1 | 4096 | - | - | - | - | -  | -  | -  | -  | -  | -  | -  |
| J    | JAL     | 12 | 1 | 1 |   |   | 4096 | - | - | - | - | -  | -  | -  | -  | -  | -  | -  |
| I    | BE      | 13 | 1 | 1 |   | 1 |      |   |   |   |   |    | 64 | -  | -  | -  | -  | -  |
| I    | BNE     | 14 | 1 | 1 | 1 |   |      |   |   |   |   |    | 64 | -  | -  | -  | -  | -  |
| I    | Syscall | 15 | 1 | 1 | 1 | 1 |      |   |   |   |   |    |    |    |    |    |    |    |
* Empty commands are unused opcodes for future implementation.

Registers:

| # | Name  | Type           |
|---|-------|----------------|
| 0 | $0    | zero           |
| 1 | $1    | general        |
| 2 | $2    | general        |
| 3 | $3    | general        |
| 4 | $4    | general        |
| 5 | $5/v  | general        |
| 6 | $sp/6   | stack pointer  |
| 7 | $ra/7   | return address |