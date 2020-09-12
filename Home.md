Insertion sort is equivalent to organizing a bunch of students' documents according to their ascending roll number. Starting with the second element, we equate it to the first element and swap it unless it is in order. Similarly, in the next iteration we take the third element and place it in the sub-list of the first and second elements at the right place (as the sub-list of the first and second elements is already sorted). We repeat this step in the next iteration with the fourth element of the list and place it in the sub-list which contains the first, second and third elements in the right position. We repeat that until our list is sorted. Then the steps to take are:
1. Compare the current element (say A) to the previous adjacent element in the iteration. If it is for further iteration then go to step 2.
2. Swap the two elements (the present element and the previous adjacent element in iteration (A)).
3. Compare A with its new adjacent part, previously. If they aren't correct then continue to phase 4.
4. Swap if not ordered, and repeat steps 3 and 4.
5. Keep iteration running.

### Insertion Sort Algorithm
insertionSort(array)
  mark first element as sorted
  for each unsorted element X
    'extract' the element X
    for j <- lastSortedIndex down to 0
      if current element j > X
        move sorted element to the right by 1
    break loop and insert X here
end insertionSort

# Python program for implementation of Insertion Sort 

# Function to do insertion sort 
def insertionSort(arr): 

	# Traverse through 1 to len(arr) 
	for i in range(1, len(arr)): 

		key = arr[i] 

		# Move elements of arr[0..i-1], that are 
		# greater than key, to one position ahead 
		# of their current position 
		j = i-1
		while j >=0 and key < arr[j] : 
				arr[j+1] = arr[j] 
				j -= 1
		arr[j+1] = key 


# Driver code to test above 
arr = [12, 11, 13, 5, 6] 
insertionSort(arr) 
print ("Sorted array is:") 
for i in range(len(arr)): 
	print ("%d" %arr[i]) 

# This code is contributed by geeksforgeeks
Output:

Sorted array is:
5
6
11
12
13 

Conclusion:
Insertion Sort works better with fewer components. [Insertion Sort's](https://www.javatpoint.com/insertion-sort-in-python) worst case runtime complexity is o(n2) equivalent to the one of [Bubble Sort](https://www.javatpoint.com/bubble-sort-in-python). Insertion Form, however, is considered better than kind of Bubble. Take a look at why and share down. For this guide, that is it. Lucky Python!
