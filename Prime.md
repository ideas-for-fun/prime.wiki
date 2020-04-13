Discuss generic methods that can be applied to a class of prime factorization.

One of the methods
1. Count the number of ones; when it is four; right shift until you get two ones and the least significant bit is 1; that is a prime factor. This applies to all product of 2<sup>x</sup>+1 with 2<sup>y</sup>+1 primes where x is not equal to y

Here is the short proof: Let x be less than y then
(2<sup>x</sup>+1) (2<sup>y</sup>+1) = 2<sup>x+y</sup>+2<sup>y</sup>+2<sup>x</sup>+1
When this is right shifted y times we have 2<sup>x</sup>+2<sup>0</sup>=2<sup>x</sup>+1

2. When the number matches /^1+0*1+$/. This is true when 2<sup>x</sup>-1 is multiplied with 2<sup>y</sup>+1 where they are primes. Here right shift until there are no zeros and the least significant bit is 1;

Here is the short proof: Let x be less than y then
(2<sup>x</sup>-1) (2<sup>y</sup>+1) = 2<sup>x+y</sup>-2<sup>y</sup>+2<sup>x</sup>-1
When this is right shifted y times we have 2<sup>x</sup>-2<sup>0</sup>=2<sup>x</sup>-1

3. When the number matches `/^(1+0)1+(~$1)$/` where first match any number of ones followed by a zero (1+0) is a number and `(~$1)` is its ones complement. Now number $1+1 is a factor. This pattern matches the product of (2<sup>x</sup>-1) (2<sup>y</sup>-1)=2<sup>x+y</sup>-2<sup>y</sup>+2<sup>x</sup>+1 Here either the last two factors 2<sup>x</sup>+1 can be used to compute (2<sup>x</sup>-1) or the number to the left of first 0 from the left hand side can be extracted and added with 1 to arrive at the factor.