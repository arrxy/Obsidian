## **A. Foundations**

1. Why does text compression work? Give the four kinds of redundancy from the slides. Explain "compression = prediction + coding", and say whether Huffman, arithmetic coding, PPM and gzip are prediction, coding, or both. Why is it good to keep the two steps separate?
2. Define lossless and lossy compression in terms of f: D → C. Give examples of each, and explain why lossy compression is wrong for text and inverted indexes.
3. _(Calc)_ The probabilities are a = 0.6, b = 0.2, c = 0.1, d = 0.1. (i) Compute the entropy H. (ii) How many bits per symbol does a fixed-length code use? (iii) Give a Huffman code and its average length. (iv) Why can't Huffman reach H here?

## **B. Huffman**  
4. _(Calc)_ The probabilities are A = 0.4, B = 0.3, C = 0.15, D = 0.1, E = 0.05. Build the Huffman tree with the min-heap algorithm, showing every extractMin/merge step. Give each code length and the average bits per symbol, and compare it with H ≈ 2.01.  
5. Use the code lengths from Q4 to build the **canonical** Huffman code. Encode "BAD" and decode `1100111110`. What makes a Huffman tree "canonical"? Give two reasons everyone uses CHTs in practice, and explain how table decoding with cmin works.  
6. Is Huffman optimal? Answer "in what sense", using the p(a) = 0.999 example. In which special case does Huffman match arithmetic coding, and what is the most Huffman can lose per symbol?

## **C. Arithmetic coding, ANS, adaptive coding**  
7. _(Calc)_ The probabilities are a = 0.8 (lower part of the interval) and b = 0.2. Encode "aab" and show the interval after each symbol. Then give the slide-style representation (bit string, level, length) using the binary tree of dyadic points (.5 at the root, .25/.75 on level 2, and so on). Compare the number of bits with −log₂(interval size).  
8. _(Calc)_ The probabilities are a = 0.7 (lower part) and b = 0.3. Decode the value 0.6 for a message of length 3.  
9. Explain why arithmetic coding reaches the entropy bound: what is the expected interval size after n symbols, and why does that give about nH bits? Name two practical problems with arithmetic coding. When does it beat Huffman, and when is Huffman the better choice?  
10. What is ANS? What problem does it solve compared with AC and Huffman, what is its core idea (in contrast to shrinking intervals), and who uses it?  
11. Adaptive coding: why is it needed, and how do the encoder and decoder stay in sync without sending the probabilities? How is adaptive Huffman done in practice (blocks), and what three options are there for coding the next block?

## **D. PPM and gzip**  
12. PPM: what is an order-k context? Why can't it just keep tables for 3 to 5 previous symbols (do the 256ᵏ arithmetic)? How does it grow contexts selectively (the bca → abca/bbca/... example)? Why does it use AC instead of Huffman, and what is its downside?  
13. _(Calc)_ Run gzip-style parsing on `CABDCABDACABDCABQRQRQRQRA`. Use a minimum match length of 3, take the longest match, break ties by taking the closest, and write copies as (length, offset) like the slides. Then decode `X Y Z (5,3) W (4,6)`.  
14. How does gzip find earlier occurrences? Cover the hash on 3 characters, the linked lists, the 16KB tables, keeping the last two, the longest/closest rule, and why no deletion is needed. Why keep the window under 32KB and the tables small (give three reasons)? Why not just hash 6 to 10 characters?  
15. How does gzip encode the literal/copy stream? Describe the two Huffman tables and what each holds, then explain "coding with extra bits" and why the copy-length distribution justifies it. With the intervals 3, 4, 5, 6, 7–8, 9–10, 11–14, 15–18, 19–26, give the interval and the extra bits for length 13 and for length 21. What are the four parts of an encoded copy?

## **E. Inverted index compression**  
16. Why are real inverted lists compressed in blocks? What extra metadata is stored, and how does nextGEQ() use it? Give typical block sizes. Why decompress 128 postings into a temp array instead of decompressing the whole list?  
17. _(Calc)_ Convert docIDs 4, 9, 10, 27, 160, 161, 300 to d-gaps. Why are frequencies not gap-coded? Why subtract 1 from gaps and frequencies, and which methods need ints ≥ 1? Which methods compress docIDs directly instead of gaps? "Almost all lists are short, but large lists dominate the index size": what does that imply?  
18. _(Calc)_ Varbyte with the slides' convention (low 7 bits first, high bit 1 means more bytes follow). Encode 5, 130, 300, 16500. Decode `10000101 00000011 01111111`. Why is varbyte fast, and why does it compress worse than Rice?  
19. _(Calc)_ Encode the values 7, 50, 22, 37, 29 (already ≥ 0). (i) Use Rice coding with b from the average. (ii) Use Golomb coding with b = 0.69 × average, rounded. For Golomb, explain the 4-or-5-bit "rooms and doubles" fixed encoding of the remainder for your b.  
20. _(Calc)_ A list has f_t = 999 postings in a collection of N = 1,000,000 docs. Estimate g with the slides' formula and give the Rice and Golomb b. When is one global b per list as good as a per-block b, and when not? Contrast random docIDs, pages in a book and URL-sorted docIDs. Why does URL-sorted docID assignment improve both compression and query speed?  
21. _(Calc)_ Gamma-encode 1, 6, 13, 40. Decode `1110011011011`. What is delta coding? When is gamma a good choice and when a bad one?  
22. _(Calc)_ Simple9 on this sequence of 24 ints: `2 0 3 1 1 0 2 3 1 0 0 2 1 3 | 9 12 4 15 7 10 8 | 300 1 2`. How many 32-bit words does it use, and which case does each word use? Compare with the bytes varbyte would use. Why is S9 decoding fast?  
23. _(Calc)_ PForDelta with b = 4 on `3 9 17 2 6 40 5 11 33 7`. Show the layout: the header slot, the 10 four-bit slots (an exception slot holds the distance to the next exception minus 1, as on the slide) and the exception area. Why choose b so that about 90% fit? What is a forced exception and when is one needed here? Describe the two decoding phases and why they are fast.  
24. _(Calc)_ Interpolative coding of docIDs `2 5 6 11 12 13 19` in a universe of 0..23. In recursion order, give the range each docID must fall in, the value actually encoded and the bits it needs. Which docID costs 0 bits, and why? Why doesn't IPC take gaps first, and how do you code frequencies with it? What is its main drawback, and which three newer alternatives does the deck name?  
25. Caching and conclusions: compare LRU and LFU (when each wins), and say what Landlord changes. How does better compression affect cache hit ratio? According to the conclusions slide, what actually makes modern decoders fast, and why is bit vs. byte alignment "not the issue"? What did Google's 1998 index use per posting?  
26. True or false, with one line of reasoning each (final-exam style):  
	a. AC compresses better than Huffman in many cases.  
	b. Huffman is usually slower than AC.  
	c. PPM uses Huffman coding.  
	d. Canonical Huffman compresses better than general Huffman.  
	e. Canonical Huffman decodes faster than general Huffman.  
	f. Gamma coding is faster than varbyte.  
	g. PForDelta is slower than varbyte.  
	h. IPC compresses clustered sequences very well.  
	i. gzip can copy from a match 40KB back.  
	j. Golomb coding is optimal for randomly distributed gaps.


## Answers

## A.Foundations

Q1.
Text compression works because real data is redundant. 
4 kinds of redundancy:
	1. Some words appear more than others
	2. Some combinations of letter pairs are more probable than others
	3. Some symbols appear more often than others 
compression = prediction + coding

Q2.
Lossless compression is when the conversion is invertible. example gzip
Lossy compression is when the conversion is not invertible. example in images. 
Lossy compression shouldn't be done in text, as it changes meaning, context, and correctness. 
It can be done on images, videos where the result is similar to the actual file. 

Q3.
i.
a = 0.6 => $-log_2a$ = 0.737
b = 0.2 => $-log_2b$ = 2.322
c = 0.1  => $-log_2c$ = 3.322
d = 0.1  => $-log_2d$ = 3.322

H = 0.6 * 0.737 + 0.2 * 2.322 + 0.1 * 3.322 + 0.1 * 3.322 = 1.571 bits/symbol

ii. 
For fixed length, we have 4 symbols, so we need 2 bits/symbol

iii.
a = 0.6
b = 0.2
c = 0.1 
d = 0.1 

In the Heap we have ((a, 0.6), (b, 0.2), (c,0.1), (d,0.1))
The 2 minimums are c, d 
New heap ((a, 0.6), (b, 0.2), (cd,0.2))
((a, 0.6), (b, 0.2), (c,0.1), (d,0.1)) => ((a, 0.6), (b, 0.2), (cd,0.2)) => ((a, 0.6), (bcd,0.4)) => ( (abcd,1))

		root (abcd)
	left(a).          right(bcd)
				left(b).      right(cd)
							left(c) right(d)
a = 0,
b = 10
c = 110
d = 111
L = 0.6 * 1 + 0.2 * 2 + 0.1 * 3 + 0.1 * 3 = 1.6 bits/symbol

iv.
Huffman can't reach H because it has to give every symbol whole bits.

## B. Huffman

Q4.
A = 0.4
B = 0.3
C = 0.15
D = 0.1
E = 0.05

Heap ((A,0.4), (B,0.3), (C,0.15), (D,0.1), (E,0.05))
((A,0.4), (B,0.3), (C,0.15), (D,0.1), (E,0.05)) => ((A,0.4), (B,0.3), (C,0.15), (DE,0.15))
=> ((A,0.4), (B,0.3),(CDE,0.3)) => ((A,0.4), (BCDE,0.6)) => ((ABCDE,1))

			root(ABCDE)
	left(A).                 right(BCDE)
				left(B).                  right(CDE)
						left(C).             right(DE)
									left(D).          right(E)
A = 0, B = 10, C = 110, D = 1110, E = 1111
L = 0.4 * 1 + 0.3 * 2 + 0.15 * 3 + 0.1 * 4 + 0.05 * 4 = 2.05

Q5.
A(1), B(2), C(3), D(4), E(4)
A = 0
B = 10
C = 110
D = 1110
E  = 1111

BAD = 1001110
110-0-1111-10 = CAEB
Decoding is faster because a canonical code turns "walk a tree bit by bit" into "a few number comparisons plus one array lookup".

Q6.
Huffman is optimal only among codes that use a whole number of bits per symbol. Because each symbol costs at least 1 bit, it can't reach entropy when probabilities aren't powers of ½. With p(a) = 0.999, H ≈ 0.011 bits but Huffman still needs 1 bit per symbol, while arithmetic coding uses fractions of a bit and approaches H. When all probabilities are negative powers of 2, Huffman is exactly as good as AC, since it effectively rounds each probability to a power of 2. In general Huffman loses less than 1 bit per symbol versus AC (H ≤ L < H + 1). So AC is better when a few symbols dominate, and Huffman is preferable (similar size, much faster) when there are many symbols and none is very probable.

## C. Arithmetic Coding
Q7
a = 0.8
b = 0.2

a: `[0, 0.8) → a: [0, 0.64) → b: [0.512, 0.64). Width = 0.8 · 0.8 · 0.2 = 0.128. Shallowest dyadic node inside: level 1 (0.5) no, level 2 (0.25, 0.75) no, level 3: 0.625 = 0.101₂ yes → store ("10", 3, 3). That's 2 bits of string, versus −log₂ 0.128 ≈ 2.97 ideal bits, and versus ≥ 3 bits for Huffman (1 bit per symbol).`


Q11.


Q13.
CABDCABDACABDCAB QRQRQRQRA

C A B D (4,4) A (7,9) Q R (6,2) A

`X Y Z (5,3) W (4,6)`
X Y Z X Y Z X Y W X Y Z X


Q17.
Convert docIDs 4, 9, 10, 27, 160, 161, 300 to d-gaps. Why are frequencies not gap-coded? Why subtract 1 from gaps and frequencies, and which methods need ints ≥ 1? Which methods compress docIDs directly instead of gaps? "Almost all lists are short, but large lists dominate the index size": what does that imply? 

(4, 9, 10, 27, 160, 161, 300) => (4, 5, 1, 17, 133, 1, 139)

Q18.
Varbyte with the slides' convention (low 7 bits first, high bit 1 means more bytes follow). Encode 5, 130, 300, 16500. Decode `10000101 00000011 01111111`. Why is varbyte fast, and why does it compress worse than Rice?  

5 = 00000101
130 = 1.2 + 128.1 = `1-0-0-0-0-0-1-0` `0-0-0-0-0-0-0-1` 
300 = 1.44 + 128.2 = `1-0-1-0-1-1-0-0` `0-0-0-0-0-0-1-0` 
16500 = 1.116 + 128. 0+(128 * 128) * 1 = 
`1-1-1-1-0-1-0-0` `1-0-0-0-0-0-0-0` `0-0-0-0-0-0-0-1` 

`10000101 00000011 01111111`
128 * (2 + 1) + (1 + 4), (127) = 389, 127


Q19.
Encode the values 7, 50, 22, 37, 29 (already ≥ 0). (i) Use Rice coding with b from the average. (ii) Use Golomb coding with b = 0.69 × average, rounded. For Golomb, explain the 4-or-5-bit "rooms and doubles" fixed encoding of the remainder for your b.  

rice
(7 + 50 + 22 + 37 + 29)/5 = 29 => 16 2^4
7 = 0 0111
50 = 1110 0010
22 = 10 0110
37 = 110 0101
29 = 10 1101

Columb = 0.69 x 29 = 20.01 = 20
7 = 0 0111
50 = 110 1010
22 = 10 0010
37 = 10 11011
29 = 10 1001

Q21.
 Gamma-encode 1, 6, 13, 40. Decode `1110011011011`. What is delta coding? When is gamma a good choice and when a bad one? 

1 => 1 => 1 => 0 => / => 0
6 => 110 => 3 => 110 => 10 => 110 10
13
40

Q22.
Simple9 on this sequence of 24 ints: `2 0 3 1 1 0 2 3 1 0 0 2 1 3 | 9 12 4 15 7 10 8 | 300 1 2

(0010) 2 0 3 1 1 0 2 3 1 0 0 2 1 3