WRITTEN ANSWERS: 

PART: 4
4.2 Explain the bug. Which test failed, and why?
The test failed since the find_max_v1 starts with max_val  = 0, which assumes the largest number is at least 0. That's why the -2 and empty list became an error, where the functions returns 0 instead of the correct answer.

PART: 5 
1. When n becomes 10 times bigger, what happens to the linear search count? What about binary
search?
2. In the lecture, we said binary search needs about 20 checks for 1,000,000 names. Does your table
agree?
3. Binary search is much faster. Why can't we always use it?

1. When n becomes 10 times bigger, the linear search count also becomes 10 times bigger. In my table, it went from 10 to 100 to 1000 checks. Binary search barely changed. It only increased by about 3 checks each time, because it halves the list with every check.
2. Yes, my table agrees with the lecture. For n = 1000000, binary search needed only 20 checks, while linear search needed 1000000
3. We can't always use binary search because it only works on a sorted list. If the list is unsorted, it can give wrong answers, and sorting it first takes extra time. For a small list or one-time search, linear search is simpler and fast enough.

PART: 6 
1. Run it 3 times. Are the times exactly the same each run? Why or why not?
2. Compare your times with a classmate's. Are they the same? What does this tell you about using a
stopwatch to compare algorithms?

1. No, the times are not exactly the same each run. The computer is also running other things in the background (programs, memory, CPU), so the time changes a little every time.
2. No, my times differ from my classmates, since each computer has different speed, hardware, and background tasks. This shows that a stopwatch is unreliable for comparing algorithms, since the result depends on the machine.

PART: 7 
1. Read it: can I explain every line? - Yes. It starts with the first item, loops through the list, and replaces largest whenever it finds a bigger number.
2. Check the properties: is every step clear? Does
it always stop? - Every step is clear, and it always stops because the loop ends when the list ends.
3. Try the edge cases from Part 4: which pass,
which fail? - All pass except the empty list. It fails with a confusing IndexError instead of a clear message. 
4. Count the steps: about how many comparisons
for n items? - About n comparisons for n items. It compares the first item with itself, so it does one more than needed, but it still grows in a straight line with n.

Did the AI's code have any problems? If it used Python's built-in max(), explain what it does with an
empty list. - Yes, which is the empty list test where it crashes with IndexError. The fix is the same in part 4: if len(numbers) == 0 and raise a clear ValueError. The loop also starts at the first item, which is unnecessary but harmless.

REFLECTION: 
1. Which part of today's lab was the hardest? What did you do when you got stuck?
2. In your own words, why do we count steps instead of only timing our programs?

1. The hardest part was testing the empty list in Part 4. At first I wrote assert find_max([]) == none, but it crashed with ValueError because the function raises an error instead of returning the value. When I got stuck, Iread the error message and learned that try can catch the error and prove it was raised. After that, all test passed
2. We count steps instead of only timing programs because time depends on the computer or hardware. The same code can run at different speeds depending on the hardware and what else is running, and my 3 runs give me different times. Counting steps gives the same result on every machine, and it shows how the work grows as n gets bigger, like binary search needing only 20 checks for 1000000 items. 

