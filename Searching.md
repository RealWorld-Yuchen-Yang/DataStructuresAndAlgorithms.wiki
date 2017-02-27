# Binary Search
If the array is to some extent **sorted**, strive for **time complexity O(logn)**, which is by using binary search:<br/>
Binary Search: <br/>
When first != last, compare the mid with the given target, move the first/last toward mid in each iteration<br/>
Note when find <br/>
* lowerBound, testing condition would be, target>nums[mid]
* upperBound, testing condition would be, target>=nums[mid]