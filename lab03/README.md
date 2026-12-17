
Lab 3: Recursion Lab

This lab was about writing recursive functions, counting how many times they call themselves, and checking those counts against the recurrences and Master Theorem from the lecture. One result that matched the lecture: the balanced function did exactly n log2 n units of work, just like T(n) = 2T(n/2) + n predicts. One result that surprised me: naive fib(30) made 2,692,537 calls, while the loop version needed only 30 additions. I also learned that a short function like total(A[1:]) can hide a copying cost and fail on a list of 2,000 numbers.
