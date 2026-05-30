## Loop Invariant Technique

In my own words, loop invariant technique is a technique that checks the beginning, the middle part, and the end of the loop(can be any loop) to make sure the loop is correctly working.

## The loop invariant of the loop in my merge() function

while i < len(left) and j < len(right): 

Above is the loop invariant of the merge() function loop. 

## The initialization step

The "result" list is trivially sorted. (Since the list is empty, the list is sorted. It can't be unsorted)

## The maintenance step

In each iteration, the left element and the right element is compared, then the smaller element will get added into the "result" list. These iteration will keep going, sorting from smallest to largest elements.

## The termination step

The loop stop when one of the subarray length reaches 0, where the remaining elements will be added onto the "result" list. 
