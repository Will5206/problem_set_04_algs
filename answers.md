# CMPS 6610 Problem Set 04
## Answers

**Name:**____Will Silver Wagman___


Place all written answers from `problemset-04.md` here for easier grading.




- **1d.**

File | Fixed-Length Coding | Huffman Coding | Huffman vs. Fixed-Length
----------------------------------------------------------------------
f1.txt    |                     |                |
alice29.txt    |                     |                |
asyoulik.txt    |                     |                |
grammar.lsp    |                     |                |
fields.c    |                     |                |

f1.txt | 1340 | 826 | 0.6164
alice29.txt | 1039367 | 676374 | 0.6508
asyoulik.txt | 876253 | 606448 | 0.6921
grammar.lsp | 26047 | 17356 | 0.6663
fields.c | 78050 | 56206 | 0.7201

there's a trend -  huffman costs less than fixed-length on every file, with ratiosbetween about 0.62 and 0.72 (a 28% to 38% savings). huffman can never beworse dsince a fixed-length code is itself a prefix code and huffman is
optimal among prefix codes. the savings come from uneven character frequencies -common characters get short code words.


- **1e.**


let n =|Sigma|
N = document length
k = floor(log n)

with equal frequencies the huffman tree is as balanced as possible:
2^(k+1) -n characters get code words of length k and the other
2(n-2^k) characters get code words of length k+1. each character appears N/n times so cost = N*(k+2-2^(k+1)/n) bits.

if n is a power of 2 this is exactly N *logn which is the same as fixed-length.
otherwise it is between N*floor(logn) and N*ceiling(logn).

Yes - it is consistent: the cost per character depends only on n and  not on the contents of the document.

- **2a.** Construct a binary min-heap algorithm


view A as an almost-complete binary tree (children of index i are at
2i+1 and 2i+2)

build the heap bottom-up:
    heapify(i):
        if i is a leaf: return
        heapify(left(i)) and heapify(right(i))
        sift_down(i)              #swap i with its smaller child until heap property holds

call heapify(0). correctness: once both subtrees of i are heaps, sifting i down makes the whole subtree rooted at i a heap.



Work: sift_down on a node of height h costs O(h), and there are at most ceiling(n/2^(h+1)) nodes of height h.

so:

W(n) = sum_{h=0}^{log n} ceiling(n/2^(h+1)) *O(h)
     = O(n *sum_{h>=0} h/2^h) =O(n)

because sum h/2^h = 2.

the same -> W(n) =2W(n/2) +O(log n) =O(n).

- **2b.** Span of your algorithm


the sift_down at the root is sequential and costs O(logn)
so S(n) =S(n/2) +O(logn) =O(log^2n).

the two recursive calls work on disjoint subtrees so they run in parallel.



- **3a.** Greedy algorithm for making change




while N >0: choose the largest denomination 2^j with 2^j<=N
give one coin of value 2^j and set N = N-2^j.

equivalently: for i = k down to 0 give floor(N/2^i) coins of value 2^i
and set N =N mod 2^i.


- **3b.** Optimality proof



greedy choice: Let 2^j be the largest denomination <= N. Claim: every
optimal solution contains a 2^j coin. Suppose an optimal solution O has none. then all its coins are from 2^0, ..., 2^(j-1). O cannot have two coins of the same value 2^i (i < j), because replacing them with one 2^(i+1) coin gives the same sum with fewer coins. So O has at most one of each, and its total is at most 2^0 + ... + 2^(j-1) = 2^j-1 < N. contradiction so O contains a 2^j coin.

Optimal substructure: Let O be optimal for N and contain a 2^j coin.
then O minus that coin is optimal for N - 2^j. If not, there is a solution O' for N-2^j with fewer coins, and O' plus a 2^j coin solves N with fewer coins than O

conclusion: N =0 needs 0 coins. For N>0, greedy takes 2^j, which is in an optimal solution, and by induction it solves N-2^j
optimally so greedy uses 1 +OPT(N -2^j) =OPT(N) coins.

contradiction.


- **3c.** Work and span of your algorithm



the loop over denominations runs k+1 times with O(1) work each, so the
work is O(k) which is O(logN) when the denominations go up to N. 

each step needs the remainder from the previous step, so it is sequential and the span is also O(k) =O(log N).

- **4a.** Fortuito counter example proof


denominations {1, 3, 4}, N = 6. Greedy takes 4, then 1, then 1: 3 coins


the optimal solution is 3 + 3: 2 coins.



- **4b.** Optimal substructure property




property: let O be an otpimal way to make change for N and let D_i be any coin in O. then O minus that coin is an optimal way to make change for N -D_i.

proof: O minus the coin sums to N -D_i  so it is a valid solution for
N -D_i. suppose it is not optimal ten there is a solution O' for
N - D_i with fewer coins. O' plus one D_i coin sums to N and uses fewer coins than O thus contradicting the optimality of O.

So if C(m) is the fewest coins needed to make m:
C(0) = 0
C(m) = 1 +min over all i with D_i<=m of C(m-D_i)
C(m) =infinity if no such i gives a finite value


- **4c.** Fortuito dynamic programming algorithm



bottom-up: fill a table C[0..N] using the recurrence above for m = 0, 1,...,N. change is possible iff C[N] is finite and C[N] is the
fewest coins. to recover the coins store for each m the denomination that achieved the min andthen walk back from N.

work: N +1 subproblems - each a min over at most k +1 denominations so
O(N *k)


span: the min for one subproblem can be computed in parallel in O(logk) span but C(m) depends on smaller subproblems and the longest dependency chain has length up to N.s o the span is O(Nlogk).


- **5a.** Weighted task selection: Optimal substructure?


yes.

sort the tasks by finish time and let a_last be the task with the
latest finish time. let O be an optimal solution for A.

CASE 1: a_last is not in O - then O is an optimal solution for
A -{a_last}. if some solution for A -{a_last} had greater value then it would also be a valid solution for A with greater value than O.



CASE 2: a_last is in O --- let A' be the set of tasks that finish at orbefore s_last. then O -{a_last} is an optimal solution for A'. It is valid for A' because every other task in O must be compatible with a_last. if some solution S' for A' had greatre value than O-{a_last} then S' +{a_last} would be a valid solution forA with greater value than O. -contradiction.

in both cases an optimal solution contains optimal solutions to
subproblems.


- **5b.** Does the greedy choice property hold?



no. 

thte natural greedy criteria all fail.
tasks are written (s,f,v).

1.earliest finish time: a0 =(0, 1,1), a1 =(0,2, 10). They overlap.
   Greedy picks a0 for value 1. Optimal is a1 for value 10.

2. highest value first: a0 =(0, 10,5), a1 =(0,5,4), a2 =(5,10, 4).

greedy picks a0 for value 5. Optimal is a1 + a2 for value 8.

3.
highest value per unit time: a0 = (0,1,2), a1 =(0, 10, 10).

they overlap. greedy picks a0 (ratio 2 vs 1) for value 2. optimal is a1 for value 10.






- **5c.** Dynamic programming algorithm for Weighted Task Selection



sort the tasks by finish time, so f_0<= f_1<=...<=f_(n-1).

for each task j, let p(j) =the number of tasks with finish time <= s_j


since the tasks are sorted by finish time then these are exactly tasks
0,...,p(j)- 1 and p(j) can be found by binary search.

let OPT(i) =the maximum value achievable using only the first i tasks
(tasks 0, ...,i-1).

OPT(0) =0
OPT(i) = max( OPT(i-1),  # skip task i-1
v_(i-1) +OPT(p(i-1)) ) # take task i-1

this is the two cases from 5a. The answer is OPT(n). to recover the tasks record which case won at each i and walk back from n.


Work:
sorting is O(n log n).
computing all p(j) by binary search is O(nlogn). the table has n +1 entries at O(1) each so O(n).


Total: O(nlogn).

span: sorting is O(log^2 n) and all p(j) can be computed in parallel in O(log n). but OPT(i) depends on OPT(i-1) so the table is a dependency xhain of length n and must be filled sequentially. 

total span: O(n).