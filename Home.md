# Knuth–Morris–Pratt algorithm

Knuth-Morris and Pratt introduce a linear time algorithm for the string matching problem. A matching time of O (n) is achieved by avoiding comparison with an element of 'S' that have previously been involved in comparison with some element of the pattern 'p' to be matched. i.e., backtracking on the string 'S' never occurs.
<br>
<br>
<br>
<br>
<br>
<br>
<br>
## Components of KMP Algorithm:
### 1. The Prefix Function (Π): <sub>The Prefix Function, Π for a pattern encapsulates knowledge about how the pattern matches against the shift of itself. This information can be used to avoid a useless shift of the pattern 'p.' In other words, this enables avoiding backtracking of the string 'S.'<sub/>

<br>

## 2. The KMP Matcher: <sub>With string 'S,' pattern 'p' and prefix function 'Π' as inputs, find the occurrence of 'p' in 'S' and returns the number of shifts of 'p' after which occurrences are found.</sub>

<br>

## The Prefix Function (Π)