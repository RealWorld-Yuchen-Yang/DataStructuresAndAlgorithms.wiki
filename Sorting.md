# **Quick Sort** （Use in cases whose input is not large）：
## Step1： 
Quick Sort should be applied in one array, and quick sort is recursive<br/>
##Step2： 
Randomly choose a pivot, but in order to decrease the possibility of ending in worst situation, we usually<br/> choose "median of num[left], num[right], num[(left+right)/2]". (Also, it is arbitrary)<br/>
##Step3:
 After finding the pivot, we store it at the "front of tail array", which is nums[right-1] <br/>
##Step4:
 Use two pointers, starting from both side of the array,<br/>
       until i reaches the first element > pivot<br/>
             j reaches the first element < pivot<br/>
       if at the moment i < j<br/>
         we swap the value at index i and j, that is: tmp = nums[i];nums[i]=nums[j]; nums[j]=tmp<br/>
       Otherwise<br/>
         we break out the loop<br/>
##Step5: 
we swap the pivot from the end of the "end of the head array", which is nums[i]<br/>

##Step6: 
we recursively quick sort the head array and the tail array respectively,<br/>
       and at the moment, the previous round's pivot will not be included in any of them, that is<br/>
       quickSort(nums, left, i-1)<br/>
       quickSort(nums, i+1, right)<br/>
<br/>
# **Bucket Sort**
##Step1:
 Find the MIN and MAX value of the array<br/>
##Step2: 
Arbitrarily choose #k buckets,<br/>
       so that each bucket contain value range is (MAX-MIN)*(x/k), <br/>
       where x={1, 2, ... k}<br/>
##Step3:
 Then we can apply any sorting algorithm to each of the buckets<br/>
##Step4: 
After sorting each bucket, we combine them as a whole, as the final result<br/>
<br/>
# **Counting Sort**(An extreme case of bucket sort, when bucket number is maximum)
##Step1: 
find the MIN and MAX value of the array<br/>
##Step2: 
Initialize #(MAX-MIN+1) counters, one counter for each possible value in the value range of [MIN, MAX]<br/>
##Step3: 
Go over the array again, use counters to count the appearance of each element of the array<br/>
##Step4:
 Reassign the array with (each element) * (their appearance)<br/>
<br/>