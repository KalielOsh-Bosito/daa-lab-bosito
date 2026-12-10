Part 4
Test 2 is failed why? the max_val starts at 0. No number is greater than 0, so the if never runs and the function return 0, a value that isn't even in the list

Part 7
No connection problems. One small inefficiency: numbers[1:] makes a copy of the list, which uses extra memory, but it doesn't change the number of comparisons.
If the code had used Python's built-in max(): on an empty list, max([]) raises a ValueError (with a message like "max() arg is an empty sequence", depending on the Python version =).
It does not return 0 or fall silently, so it handles the empty case safely, though its error message is less specific than a custom one.

Reflection:
1.) The hardest part for me was the Python if-Else problem on HackerRank. I kept getting a SyntaxError because I typed <== instead of <=, and I also wasn't sure how to cover every case (odd numbers, 2 to 5, 6 to 20, and above 20). When I got stuck, I used an AI tool to help me with the problem, and it pointed to the exact line and fixed the typo.

2.)Steps are counted because the number of instructions executed by a program is independent of the computer on which it is executed. However, during our timing test, the same code ran for different amounts of time on each execution, and a classmate's computer ran for different amounts of time. Counting steps enables us to compare the algorithms fairly and reveals the growth of the work required as the input increases.
