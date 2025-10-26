# Basics Math:  

## 1. know  language  

- stl in cpp, 
- collections in java 

## 2. Time Complexity 

 - very important , there are three we find with t.c with using three natation 
 - big O, Omega, Theta 
 - big O, find worse case time taking, 
 - theta, find upper and lower bound,  average time, 
 - Omega, find lower bound, best case  

 ## Problem Sections

 ## 1. count digit

  - by for loop, use module, remove last digit can find
  - `taking log` very important, ex 348 -> three digits,  
   log(348)base 10 -> give 2 and add 1 give 3,   
   ex log<sub>10</sub>(100)  -> 2 add + 1 -> get 3  
  - use Math.log10(x) in java

## 2. reverse a number 

## 3. check palindrome

- mirror should be form

## 4. gcd and Hcf

- gcd(a, b) = gcd(b, a%b), a>b 
- or b == 0 ? a : gcd(b, a%b)

## 5. Armstron number 

- ex 153 -> 1^3+5^3+3^3 = 153 , it's a armstrong number 
- here 3 is how many digit of the number, it's not fix

## 6. Print All Divisors  
Input: N = 36  
Output: [1, 2, 3, 4, 6, 9, 12, 18, 36]    
Explanation: The divisors of 36 are 1, 2, 3, 4, 6, 9, 12, 18, 36.
- can use loop , t.c O(n),
- optimed way, <mark>we know half factor lies, 1 to sqrt of the number</mark>, t.c -> O(sqrt(n)), can use Math.sqrt()

## check for prime  
ex n=11 , prime h, 
ex n = 10, not a prime 
- user brute force, loop b/w 1 to n any no divisible or not, t.c O(n),
- use logic factor lies  1 to sqrt, so if no factor found b/w 1 to sqrt(n), prime



