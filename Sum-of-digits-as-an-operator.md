Integrity checks in network systems often use sum of all digits.

# sod Definition:
a sod n where both a and n are natural numbers is defined as the operation that represents recursive sum of all digits in number a until it is in the open range (0,n) that excludes both limits 0 and n from the results. For 12345 sod 10 = 15 sod 10 = 6. This is the recursive sum.

Similar to modulo operation this has some nice properties, such as 
1. For any consecutive numbers a and b
12345 sod 10 = 6 then 12346 sod 10 must be 7. The converse is also true when 12346 sod 10 is 7 then 12345 sod 10 must be 6.

2. Any addition preserves the distributive property (sod applied before or after addition)
23 sod 10 + 48 sod 10 = 71 sod 10. 
LHS: 5 + 12 sod 10 = 5 + 3 = 8
RHS: 71 sod 10 = 8

3. Any multiplication preserves distributive property (sod applied before or after multiplication) 
23 sod 10 * 48 sod 10 = 1104 sod 10
LHS: 5 sod 10 * 12 sod 10 = 5 sod 10 * 3 sod 10 = 15 sod 10 = 6
RHS: 1104 sod 10 = 6

This sod operation forms a ring on addition, subtraction and multiplication. Specifically, its transitions are similar to modulo operator. 

a sod n * b sod n = (a*b) sod n

Now,
a sod n * 1 sod n = a sod n
1 sod n is the identity

---------------
# 1. *Add by 1* Proof: 
Addition by one preserves transition relationship.
(a+1) sod n moves one step on the right hand side in number line. Transitions are similar to modulo operation without a zero. It starts with 1 sod n starts with 1 and transitions to 2, 3 and so on until it reaches n-1. At this point, it comes back to 1.

![Diagram](https://github.com/ideas-for-fun/prime/raw/master/sod.pdf)

1 sod 10 = 1, 2 sod 10 = 2 and so on. 9 sod 10 = 9 and 10 sod 10 is 1, 19 sod 10 is 1 and 20 sod 10 is 2. There is a mathematical proof behind this.

a. Induction Proof: 
When n = 10
Base case 1 sod 10 = 1

b. Induction step: Assume a sod 10 = b, then (a+1) sod 10 = (b+1) sod 10

i. Special case: 'a' sod 10 degenerates to 9 and 'a+1' sod 10 is 1. 9 is followed by 1 in terms of transition. This follows the transition.

Now, there are two cases, 'a' does not end with 9 and 'a' ends with 9.
ii. Case 1: 'a' does not end with 9
(a+1) increases the last digit in the number 'a' by 1. Now, when sum of digits of 'a' is 'b' in the first recursive step then sum of digits in 'a+1' is 'b+1'. 

iii. Case 2: 'a' ends with 9 
(a+1) increases the last digit in the number 'a' by 1. 
Now, the last digit for a is 9 and (a+1) is 0. Both these digits do not impact the sod. x sod 10 + 0 sod 10 = x sod 10 = x sod 10 + 9 sod 10. This is a crucial observation. 
Now, removing the last digit from the sod operation for 'a' and 'a+1' makes it two consecutive numbers that must now be recursively processed until they do not contain 9 and 0. For example, when considering 289 and 290 when last digits are eliminated, they become 28 sod 10 and 29 sod 10 which are consecutive and follow Case 1.

Another example is 999 sod 10 and 1000 sod 10. Recursively, last digit is eliminated to form 99 and 100, then 9 and 10. At this point, special case is applied to show that this indeed follows the transition. For numbers with patterns other than /^9+$/, the special rule need not be invoked.

Thus, proved. Here, proof is presented for n=10, however this can be proved for any n >1.

# 2. *General addition* Proof : 
Addition by another number preserves transition relationship.
a sod n + b sod n = (a+b) sod n

is same as a sod n + (1 sod n + 1 sod n ... + 1 sod n) b times. So, the proof for adding by one can be  iteratively applied to reach to the end transition. When the transitions move to the right on the number line and then circularly to the start. Upon traversing 'b' steps, it will reach the same destination and sod was applied before or after the addition does not alter the end result.

# 3. *General multiplication* Proof: 
a sod n * b sod n = (a*b) sod n
Now, this can be written as (a sod n + a sod n + ... + a sod n) b times. Using the iterative proof, this is also true.