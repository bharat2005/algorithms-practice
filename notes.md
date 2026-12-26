<img width="882" height="407" alt="Pasted image 20261128160205" src="https://github.com/user-attachments/assets/67daeea8-1a17-48d5-92d8-fff420a4f229" />
Here is the refined Markdown with proper line breaks and clean math formatting so each identity renders on its own line:

## 1. Square Identities

* $(a + b)^2 = a^2 + 2ab + b^2$
* $(a - b)^2 = a^2 - 2ab + b^2$
* $(a + b)(a - b) = a^2 - b^2$

## 2. Multiplication Identities

* $(x + a)(x + b) = x^2 + (a + b)x + ab$
* $(a + b + c)^2 = a^2 + b^2 + c^2 + 2(ab + bc + ca)$

## 3. Cube Identities

* $(a + b)^3 = a^3 + b^3 + 3ab(a + b)$
* $(a - b)^3 = a^3 - b^3 - 3ab(a - b)$

## 4. Sum and Difference of Cubes

* $a^3 + b^3 = (a + b)(a^2 - ab + b^2)$
* $a^3 - b^3 = (a - b)(a^2 + ab + b^2)$

## 5. Three Variable Identity

* $a^3 + b^3 + c^3 - 3abc = (a + b + c)(a^2 + b^2 + c^2 - ab - bc - ca)$
* If $a + b + c = 0$, then $a^3 + b^3 + c^3 = 3abc$

## 6. Useful Shortcuts

* $(a + b)^2 + (a - b)^2 = 2(a^2 + b^2)$
* $(a + b)^2 - (a - b)^2 = 4ab$
* $(a + b + c)(a + b - c) = (a + b)^2 - c^2$

## 7. Special Identities

* $(a + b)^3 + (a - b)^3 = 2a(a^2 + 3b^2)$
* $(a + b)^3 - (a - b)^3 = 2b(3a^2 + b^2)$
* $(a^2 + b^2)^2 = a^4 + 2a^2b^2 + b^4$
* $(a^2 - b^2)^2 = a^4 - 2a^2b^2 + b^4$

# Comprehensive Bit Manipulation & Bitmask Set Operations Master Sheet

## Part 1: Core Arithmetic & Shift Foundations

### 1. AND (&) — The Masker & Filter
- Neutral / Zero: `n & 0 = 0`, `n & (-1) = n`, `n & n = n`
- Parity Check: `n & 1 = n % 2` (Checks if odd/even)
- Bit Testing / Clearing: 
  - `n & (1 << k)` = Check $k$-th bit
  - `n & ~(1 << k)` = Clear $k$-th bit
- Rightmost Bit Hacks:
  - `n & (n - 1)` = Removes rightmost set bit (Clears lowest active bit)
  - `n & (-n)` = Isolates rightmost set bit (Keeps only lowest active bit)

### 2. OR (|) — The Stuffer & Setter
- Neutral / Identity: `n | 0 = n`, `n | (-1) = -1`, `n | n = n`
- Parity Manipulation: `n | 1` = Make number odd
- Bit Setting: `n | (1 << k)` = Set $k$-th bit

### 3. XOR (^) — The Toggle & Difference Detector
- Self-Cancellation: `n ^ n = 0`, `a ^ b ^ b = a`, `a ^ a ^ a = a`
- Identity / Inversion: `n ^ 0 = n`, `n ^ (-1) = ~n` (Bitwise NOT equivalent)
- Toggling:
  - `n ^ 1` = Toggle last bit
  - `n ^ (1 << k)` = Toggle $k$-th bit
- XOR Range Pattern (1 to n):
  - `n` if `n % 4 == 0`
  - `1` if `n % 4 == 1`
  - `n + 1` if `n % 4 == 2`
  - `0` if `n % 4 == 3`

### 4. NOT (~) — The Inverter
- Two’s Complement Rule: `~n = -n - 1`
- Inversion Identity: `~0 = -1`, `~(-1) = 0`, `~~n = n`

### 5. LEFT SHIFT (<<) — Fast Multiplication
- `n << k = n * (2^k)`

### 6. RIGHT SHIFT (>>) — Fast Division
- `n >> k = floor(n / 2^k)`


---


## Part 2: Advanced Bit Manipulation & Branchless Tricks

| Technique / Hack                | Bitwise Expression (Kotlin / General)                     | What it does / Description                                                    |     |                                                 |
| :------------------------------ | :-------------------------------------------------------- | :---------------------------------------------------------------------------- | --- | ----------------------------------------------- |
| **Check Power of 2**            | `n > 0 && (n and (n - 1)) == 0`                           | Returns true if $n$ is a power of 2 ($1, 2, 4, 8, \dots$).                    |     |                                                 |
| **Swap Two Variables**          | `a = a xor b; b = a xor b; a = a xor b`                   | Swaps integer values without using a temporary variable.                      |     |                                                 |
| **Check Opposite Signs**        | `(a xor b) < 0`                                           | Returns true if $a$ and $b$ have different signs (positive/negative).         |     |                                                 |
| **Absolute Value (Branchless)** | `val mask = a shr 31; (a + mask) xor mask`                | Computes $                                                                    | a   | $ without using conditional `if/else` branches. |
| **Count Set Bits (Popcount)**   | `Integer.bitCount(n)` or `n.countOneBits()`               | Counts the total number of `1` bits in the integer.                           |     |                                                 |
| **Trailing Zeros / LSB Index**  | `Integer.numberOfTrailingZeros(n)`                        | Finds the index $k$ of the lowest set bit (`1` at position $k$).              |     |                                                 |
| **Leading Zeros / MSB Index**   | `31 - Integer.numberOfLeadingZeros(n)`                    | Finds the index of the highest set bit (Most Significant Bit).                |     |                                                 |
| **Iterate All Submasks**        | `for (sub in mask downTo 1) { sub = (sub - 1) and mask }` | **Crucial for Bitmask DP**: loops through all valid submasks of a given mask. |     |                                                 |


---


## Part 3: Set Operations & Bitmasks Reference Table

| Set Operation            | Mathematical Notation | Bitwise Operation (Kotlin) | Explanation / Memory Hook                      |
| :----------------------- | :-------------------- | :------------------------- | :--------------------------------------------- |
| **Union**                | A ∪ B                 | `A or B`                   | Combines elements from both sets.              |
| **Intersection**         | A ∩ B                 | `A and B`                  | Keeps only elements present in both sets.      |
| **Difference (A − B)**   | A ∖ B                 | `A and B.inv()`            | Elements in A, removing any found in B.        |
| **Difference (B − A)**   | B ∖ A                 | `B and A.inv()`            | Elements in B, removing any found in A.        |
| **Symmetric difference** | A △ B                 | `A xor B`                  | Elements in either A or B, but not both.       |
| **Complement**           | U ∖ A                 | `A.inv() and FULL_MASK`    | All elements in Universe $U$ not in A.         |
| **Subset check**         | A ⊆ B                 | `(A and B) == A`           | True if all elements of A exist in B.          |
| **Disjoint check**       | A ∩ B = ∅             | `(A and B) == 0`           | True if A and B share zero common elements.    |
| **Equality**             | A = B                 | `A == B`                   | True if both sets contain exact same elements. |
| **Membership check**     | x ∈ A                 | `(A shr x) and 1`          | Checks if element $x$ is present in set A.     |
| **Add element**          | A ∪ {x}               | `A or (1 shl x)`           | Inserts element $x$ into set A.                |
| **Remove element**       | A ∖ {x}               | `A and (1 shl x).inv()`    | Deletes element $x$ from set A.                |
| **Toggle element**       | Toggle x              | `A xor (1 shl x)`          | Adds if absent, removes if present.            |
| **Cardinality**          | ∣A∣                   | `A.countOneBits()`         | Counts total elements currently in set A.      |
| **Empty set check**      | A = ∅                 | `A == 0`                   | True if set A contains no elements.            |

