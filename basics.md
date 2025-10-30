# Basics Math:  

## 1. know  language  

- stl in cpp, 
- collections in java 

## 2. Time Complexity 

  - 10^8 is  one second keep it mind

 - very important , there are three we find with t.c with using three natation 
 - big O, Omega, Theta 
 - big O, find worse case time taking, 
 - theta, find upper and lower bound,  average time, 
 - Omega, find lower bound, best case  


 ## 3. Hashing concept 

  - we can use array as a store freq, 
  - <mark>(important for me)</mark> we can use map, to store value, read map, from gpt, it's method, how to access key, value, key value pair, and how to check any value present in map or not, and how to lookup all the key, and value and check something ,
  - Hashing ek technique hai jo kisi bhi input (jaise string, integer) ko fixed-size integer (hash code) me convert karti hai, taaki fast data storage aur retrieval ho sake.
<details>
 <summary>read more  </summary>
Hash code generate karne ke liye hash function use hota hai.

Java me har object ka apna hashCode() method hota hai jo ek integer return karta hai.

Hash code data ko buckets/indices me distribute karta hai, jisse HashMap jaise data structures me fast access hota hai.

Good hash function collisions (same hash code aana do alag inputs ke liye) kam karta hai.

Hash code se input ka original value nikalna mushkil hota hai (one-way function).

Short me:
Hashing = input ko unique integer me badalna for efficient data lookup and storage.​
</details>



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

## 7.check for prime  

ex n=11 , prime h, 
ex n = 10, not a prime 
- user brute force, loop b/w 1 to n any no divisible or not, t.c O(n),
- use logic factor lies  1 to sqrt, so if no factor found b/w 1 to sqrt(n), prime


## 8. fibonacci number

- using recursion 



## sieve of eratosthenes 
  like you have given t test cases and for each test case you have given n,  
  and your task is find is it prime or not.
  constraint t max 10^6 and n max 10^6 , now if you find for t test case and  
  check is it prime or not in older method you get tle , t.c (o(t)*sqrt(n)),

  - so define a black box that tell prime or not, 
  - basically store 1 to 10^6 , create array each index like n, and prime or not store, 
  - the box called sieve , how to find it 
    ![alt text](image.png)
  - like this , and observe something, we start marking to 2 to till n, 
  like 2 4, 6,8 ..  
  like 3, 6, 9, .. and 5, 10, 15 but observe less than root of 5 already marked the   multiple of 5  
  you got it so , 
  1. we start marking from root of the number, and multiple karte jayenge 
  2. we will mark only the sqrt of n, means after sqrt of n, we will start marking greater than n so what's the benifit , like image me if we mark multiple of 7 there is no benifit becuase hum 7*7 se mark karna start karenge and , this is not present 

  3. one thing observe , why we mark from i*i, beacuuse i * 1 already mark by 1, i*2 already mark by 2 , i * 3 already mark by 3, till i already marked that's why 
  
  4. t.c O(nlog(logn))
  <details>
  code: 

  ```java
  int N = 1000000;
bool sieve[1000001];

void createSieve() {
    for (int i = 2; i * i <= N; i++) {
        sieve[i] = true;
    }

    for (int i = 2; i <= N; i++) {
        if (sieve[i] == true) {
            for (int j = i * i; j <= N; j += i) {
                sieve[j] = false;
            }
        }
    }
}
```
[youtubeLink](https://www.youtube.com/watch?v=QDFM7Mjk2mc)

 `main point` 
 1. if you creating inside main() at max 10^6 in int datatype can create, array , int a[10^6], and if boolean  max 10^7, 
 but in `global`, int 10^6 and boolean `10^8 `. 
 2. so try to make globally

</details>






