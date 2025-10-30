
 # Binary Search  


 
 ## key point  
   - kisi bhi question me sorted h means
                think to apply binary search

   - try to find a case, a condition so that you can leave half part

- bs you know very well

- mid = s + (e-s)/2; benifit overflow nahi hoga
                   ex-   (intMax + intMax)/2   here intMax+intMax  int ki range se bahar h
                   so calculate nahi ho payega
- can you search an element given reverse sorted array-> descending

- array Agnostic Search  (ascending or descending don't given)
                do consicutive index se check kar lo

- when you will become clueless then apply what you know only

- unsorted array me bhi binary search lag jayega

- binary search on Answer - we normally move to left of right in sorted array
                in unsorted array me you have to develop criteria to prove one side is useless
                like ex peak element question


## Patterns
### 1. First and Last occurence of Element
first Occurence
intuition -> find mid == target store that because this might be first occurence
            and go left and else remain same
lly for last just right side

### 2.Count of An element
find first occurence and last diff+1 will be count

### 3. Number of times a sorted Array is Rottated
- find mid now find out a condition so that you can deside where to go
- how will you check mid is our ans -> here should be minimum it means , it must be
    greater than both
- you will see one of half array will be sorted so you can deside where to go
- one more case you will find prev and next to check mid is greater so you have to make sure
    handle the if mid will be 0th index and last index then so prev = (mid+n-1)/n means back side
    and next = (mid+1)/n , don't memorise it just keep in mind if last is mid your next should be 0th index
        how you get take test case try to find out
        if(a[mid] <= a[next] && a[mid] >= a[prev]) return mid
        if( arr[start] <= a[mid]) s = mid+1 //sorted h
        else  if( arr[mid] <= arr[end]) h = mid-1;

### 4.  find an element in rotated sorted Array
- till now i have knowlege to find out a minimum index in rotated sorted array
- when we find out it's left and it's right side both will be sorted 0 to minIdx-1  and minIdx to n-1
so apply bs to both and get


### 5. Searching in a nearly Sorted Array
- it means jo element ith index pe hona chahiye that might be in i, i-1 , i+1 any of them
- before we only check mid == target return here have to chekc mid mid-1 and mid+1 and
    s = mid+2 and e = mid-2 and take care 0th and n-1 index   check mid-1 >= s and mid+1 <= e


### 6. Find Floor of An Element in Sorted Array
- greatest element less or equal to target element or lower bound
if(a[target] <= a[mid]) s = m+1;
else h = mid -1;

return s-1 or e
- or if(a[mid] <= target se store that and simply return   go right


### 7. Ciel of an element in sorted array
- simmilary smallest element greater than target or upper bound
agar target h then return that or return just bigger

if(a[target] < a[mid]) s = mid+1;
else e = mid-1
finally return s; this always give you greater or equal  or e+1

### 8. Next Alphabetic Element
- ex  [a,c,f,h]  target f  find f ke baad kon sa leter hai   here h is our ans
same ciel question
but here if f present bhi h then give next nahi h to next wali
- or store kar lo jab bhi left me ja rahe ho suppose ki duplicate h then you have to store you can
not simply return s , store when you get big and go left

if(a[mid] == target) s= mid+1
else if(target < a[mid]) s = mid+1;
else result = mid , e = mid-1;

### 9. Find position of an element  in an infinite sorted array
- here we could not mark end position because infinite
- find range then apply bs


### 10.Index of First 1 in a binary Sorted  infinite Array
- ex 0000000...111111111....infinite
find first occurence of 1
- we can apply here range and first occurence logic


### 11. minimum diff element in a sorted array
- min ex  3 6 9      key = 7
            3-7 = 4 , 6-7 = 1, 9-8= 2  so 6 is the element which give minimum difference
-  just find upper bound that -1 get lower bound and compare to both and whatever will be min return
- if equal return that
else if (key < a[mid]  h = mid-1
else l = mid+1    finally h will place upper bound and l will place lower bound

### 12. Peak Element
- it means the element will be greater than both neghbour but
    it is not neccessary to will be max in array, just greater than both neghbour
    - maxima and minima already have studied in school time and when function change any point means
    increasing to decreasing
    - or think many valy small or big so if we are at any point of that valy we can find we are on decreasing or incraseing
    - condition laga ke check kar lo ki ye last end me nahi h mid
    - if (mid > mid-1 and mid > mid+1 ) return mid
    - mid-1 > mid > mid+1    decreasing h go left, h = mid-1
        else l = mid +1


### 13. Find Maximum element in Bitonic Array
- here a[i] kabhi bhi a[i+1] ke similar nahi hoga, this is monotonic increasing and monotonic dec
- an array is said to be bitonic if it has an increasing sequence of integers followed immediately by a
    decreasing sequence of integers.
    - isme ek hi maximum element hoga
    - to basically this problem to break down into finding peak element


### 14. search An Element in Bitonic Array
- find maximum then it's left part will be sorted and right part also will be sorted so
- apply binary search and find element


### 15. Search in Row wise and Column wise Sorted Array
- start with top right corner
- you will see you in row you are at highest no and column lowest element
- so you can judge where should go where element can meet




