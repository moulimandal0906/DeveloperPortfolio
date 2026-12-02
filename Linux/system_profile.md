# Workstation System Profile

| Component | Specification |
| :--- | :--- |
| **CPU Model & Cores** | [e.g., Intel Core i5-1135G7 @ 2.40GHz (8 Cores)] |
| **Total & Available RAM** | [e.g., Total: 7.6Gi / Available: 4.2Gi] |
| **Primary Storage** | [e.g., 512GB NVMe SSD] |
| **OS & Kernel Version** | [e.g., Ubuntu 22.04.3 LTS / Linux 6.5.0-14-generic] |

---

## Binary Number Representation

### 1. Decimal `75` to Binary (Repeated Division by 2)
* $75 \div 2 = 37$ remainder **1** (LSB)
* $37 \div 2 = 18$ remainder **1**
* $18 \div 2 = 9$ remainder **0**
* $9 \div 2 = 4$ remainder **1**
* $4 \div 2 = 2$ remainder **0**
* $2 \div 2 = 1$ remainder **0**
* $1 \div 2 = 0$ remainder **1** (MSB)

Reading the remainders from bottom to top: **$75_{10} = 1001011_2$**

### 2. Binary `110101` to Decimal (Positional Weight Method)
$$(1 \times 2^5) + (1 \times 2^4) + (0 \times 2^3) + (1 \times 2^2) + (0 \times 2^1) + (1 \times 2^0)$$
$$= (1 \times 32) + (1 \times 16) + (0 \times 8) + (1 \times 4) + (0 \times 2) + (1 \times 1)$$
$$= 32 + 16 + 0 + 4 + 0 + 1 = \mathbf{53_{10}}$$

### Why Computers Use Binary Internally
Computers use binary internally because digital circuits rely on transistors that can reliably and unambiguously represent two distinct physical voltage states—ON (1) and OFF (0)—making computation fast and resistant to electrical noise.
