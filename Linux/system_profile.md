# System Profile

| Component | Specification |
|-----------|---------------|
| CPU Model | PASTE FROM lscpu |
| CPU Cores | NUMBER |
| Total RAM | PASTE FROM free -h |
| Available RAM | PASTE FROM free -h |
| Primary Storage | SIZE, SSD or HDD |
| Operating System | NAME AND VERSION |
| Kernel | PASTE FROM uname -a |

## Binary Number Representation

### Decimal 75 to Binary
75 ÷ 2 = 37 remainder 1
37 ÷ 2 = 18 remainder 1
18 ÷ 2 = 9 remainder 0
9 ÷ 2 = 4 remainder 1
4 ÷ 2 = 2 remainder 0
2 ÷ 2 = 1 remainder 0
1 ÷ 2 = 0 remainder 1

Reading the remainders from bottom to top gives **1001011**.

### Binary 110101 to Decimal
| Bit | 1 | 1 | 0 | 1 | 0 | 1 |
|-----|---|---|---|---|---|---|
| Weight | 2⁵=32 | 2⁴=16 | 2³=8 | 2²=4 | 2¹=2 | 2⁰=1 |

32 + 16 + 0 + 4 + 0 + 1 = **53**

### Why binary?
Computers use binary because their electronic circuits have two reliable states (on and off), which is simple and dependable to build in hardware.
