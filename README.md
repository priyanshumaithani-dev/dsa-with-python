# DSA with Python

My Python practice for [NeetCode 150](https://neetcode.io/practice/practice/neetcode150), organized by topic.

## Repository layout

```text
dsa-with-python/
|-- neetcode_150/
|   |-- 01_arrays_and_hashing/
|   |-- 02_two_pointers/
|   |-- ...
|   `-- 18_math_and_geometry/
|-- docs/
|   |-- progress.md
|   `-- patterns.md
|-- templates/
|   `-- problem_notes.md
|-- .editorconfig
|-- .gitignore
`-- README.md
```

Empty topic folders contain `.gitkeep` so Git can preserve them; remove it once you add a problem.

## Topic map

| Topic | Problems | Folder |
| --- | ---: | --- |
| Arrays & Hashing | 9 | [01_arrays_and_hashing](neetcode_150/01_arrays_and_hashing/) |
| Two Pointers | 5 | [02_two_pointers](neetcode_150/02_two_pointers/) |
| Sliding Window | 6 | [03_sliding_window](neetcode_150/03_sliding_window/) |
| Binary Search | 7 | [04_binary_search](neetcode_150/04_binary_search/) |
| Linked List | 11 | [05_linked_list](neetcode_150/05_linked_list/) |
| Stack | 6 | [06_stack](neetcode_150/06_stack/) |
| Trees | 15 | [07_trees](neetcode_150/07_trees/) |
| Tries | 3 | [08_tries](neetcode_150/08_tries/) |
| Backtracking | 10 | [09_backtracking](neetcode_150/09_backtracking/) |
| Heap / Priority Queue | 7 | [10_heap_priority_queue](neetcode_150/10_heap_priority_queue/) |
| Graphs | 13 | [11_graphs](neetcode_150/11_graphs/) |
| Advanced Graphs | 6 | [12_advanced_graphs](neetcode_150/12_advanced_graphs/) |
| 1-D Dynamic Programming | 12 | [13_one_dimensional_dp](neetcode_150/13_one_dimensional_dp/) |
| 2-D Dynamic Programming | 11 | [14_two_dimensional_dp](neetcode_150/14_two_dimensional_dp/) |
| Greedy | 8 | [15_greedy](neetcode_150/15_greedy/) |
| Intervals | 6 | [16_intervals](neetcode_150/16_intervals/) |
| Bit Manipulation | 7 | [17_bit_manipulation](neetcode_150/17_bit_manipulation/) |
| Math & Geometry | 8 | [18_math_and_geometry](neetcode_150/18_math_and_geometry/) |
| **Total** | **150** | |

Use [the progress tracker](docs/progress.md) for completed problems and review dates, and [pattern notes](docs/patterns.md) for reusable ideas.

## Local setup

From this repository in PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe --version
```

Select `.venv` as your editor interpreter. Python's standard library is enough to start practicing.

## Adding a problem

Create one `snake_case` folder per problem under its topic. Keep the code, tests, and notes together:

```text
neetcode_150/01_arrays_and_hashing/two_sum/
|-- solution.py
|-- test_solution.py
`-- notes.md
```

1. Copy [the problem notes template](templates/problem_notes.md) to `notes.md` and add the original problem link.
2. Work through the problem yourself, then implement `solution.py`.
3. Put examples and edge cases in `test_solution.py`. Standard-library `unittest` works well here.
4. Record time and space complexity and what to recognize next time.
5. Update [progress](docs/progress.md), including a review date when useful.

Run a problem's tests from its folder:

```powershell
Set-Location neetcode_150\01_arrays_and_hashing\two_sum
..\..\..\.venv\Scripts\python.exe -m unittest discover -p "test_*.py"
```

The example assumes you have created the problem and its tests. Keep alternate approaches in the same problem folder, such as `solution_brute_force.py` and `solution_optimized.py`.
