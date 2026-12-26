# CS 311: Algorithms and Data Structures II

Student materials for the Spring 2027 directed study of CS 311 at Pepperdine. Files are added through the semester. A name without a link isn't out yet.

## Start here

1. Do the readiness check first. It isn't graded, and it decides what we review and what we skip.
2. Work through Parts 1 and 2 of the bridge, which comes out on Monday 1/11, that week, with its starter file. Part 1 sets up Python and the tools. Part 3 is spread over the semester, and each topic has a date.
3. Begin Unit 1 on Monday 1/18, when it comes out.

## The units

Units overlap: most begin while the problem set before is still open.

| Unit | Study guide | Problem set | Code files | Released | Due |
|---|---|---|---|---|---|
| 1. Shortest paths | Notes 1 | PS1 | starter, review | Mon 1/18 | Fri 1/29 |
| 2. Graph structure | Notes 2 | PS2 | starter, review | Mon 1/25 | Fri 2/12 |
| 3. Greedy algorithms | Notes 3 | PS3 | starter, review | Mon 2/8 | Fri 2/26 |
| 4. Divide and conquer | Notes 4 | PS4 | starter, review | Mon 2/22 | Fri 3/12 |
| 5. Dynamic programming | Notes 5 | PS5 | starter, review | Mon 3/8 | Fri 4/2 |
| 6. Network flow | Notes 6 | PS6 | starter, review | Mon 3/29 | Fri 4/9 |
| 7. Randomized algorithms | Notes 7 | PS7 | starter, review | Mon 4/5 | Fri 4/16 |
| 8. Reductions and NP-completeness | Notes 8 | PS8 | starter, review | Mon 4/12 | **Thu 4/22** |

Spring Break is 3/1 to 3/5.

## How to work through a unit

1. Open the study guide. "How to work through it", on the first page, says what to read and which problems to do each week.
2. Do the core problems first. The top of each problem set names them. The rest are optional.
3. Copy the starter file to `ps1.py` and the review file to `review.py` (`ps2.py` for PS2, and so on), and work in the copies.
4. Run your tests with `python -m pytest ps1.py` and `python -m pytest review.py`. In a new starter file, the tests are skipped until you write them.
5. Submit the three files that the problem set lists.

In units 4 and 6, write your own K3 (unit 4) or K1 (unit 6) before you open the review file, because the review file contains the same algorithm.

## Oral exams

There are two, in the week of 3/15 and in finals week. What to expect covers the format, the rules and what to know for each, and comes out on Monday 1/11.

## Readings

The main text is Jeff Erickson's [*Algorithms*](https://jeffe.cs.illinois.edu/teaching/algorithms/), which is free online. Some units also use these:

| Unit | Reading |
|---|---|
| 2 | Erickson, [Disjoint Sets](https://jeffe.cs.illinois.edu/teaching/algorithms/notes/11-unionfind.pdf) |
| 3 | Wayne, [Greedy Algorithms I](https://www.cs.princeton.edu/~wayne/kleinberg-tardos/pdf/04GreedyAlgorithmsI.pdf) |
| 4 | Wayne, [Divide and Conquer I](https://www.cs.princeton.edu/~wayne/kleinberg-tardos/pdf/05DivideAndConquerI.pdf) |
| 5 | Wayne, [Dynamic Programming I](https://www.cs.princeton.edu/~wayne/kleinberg-tardos/pdf/06DynamicProgrammingI.pdf) |
| 7 | Erickson, [Randomized Minimum Cut](https://jeffe.cs.illinois.edu/teaching/algorithms/notes/08-mincut.pdf), and [CS 473 Lecture 12](https://courses.grainger.illinois.edu/cs473/fa2019/lectures/lecture12.pdf) at Illinois |
| 8 | Erickson, [Approximation Algorithms](https://jeffe.cs.illinois.edu/teaching/algorithms/notes/J-approx.pdf) |

The "CS 310 Notes" that the guides and problem sets mention are in the [CS 310 repository](https://github.com/cupp/cs310).

## License

Copyright (c) 2026 Brad Cupp.

- **Documents** (the `.md` and `.pdf` files): [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), in [`LICENSE-DOCS`](LICENSE-DOCS).
- **Python code** (the `.py` files): MIT, in [`LICENSE`](LICENSE).
