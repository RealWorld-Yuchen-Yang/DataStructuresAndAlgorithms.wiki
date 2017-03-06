# Using recursion to solve a problem
 If a **problem** has a **recursive definition**:
 can be divided into non-determinate number of same **sub-problems** 
 and **some terminate cases**, then it can be solved by using recursion. 
 When dealing with recursion, translate the **universal equation** and **terminate case** into code respectively<br/>

# When dealing with **modification** of LinkedList
 It is better to create a dummy node before the real head. This will help get hold of the list even if modification of head occurs. <br/>
 Initialization: <br/>
 ListNode **dummy** = new ListNode(MIN/MAX_VALUE; //depends on real implementation<br/>
 ListNode **pointer = dummy**; //pointer is used to manipulate the result list<br/>
 ...<br/>
 return **dummy.next**;//dummy.next is the real head of the desired result<br/>

# For sorting, if requirement is **constant space** complexity and **O(n*logn) time** complexity<br/>
* SinglyLinkedList -> use merge sort
* DoublyLinkedList -> use quick sort

# Universal function of reversing an array
	private static void reverse(int[] nums, int begin, int end)
	{
		end--;//for end is the length of the array
		while(begin<end)
		{
			swap(nums, begin++, end--);
		}
	}

	private static void swap(int[] nums, int i, int j)
	{
		int tmp = nums[i];
		nums[i] = nums[j];
		nums[j] = tmp;
	}

