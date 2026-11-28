# SAT-solver-for-HITORI-game
School project at the Charles University, Matfyz

### Introduction
The SAT solver used is [Glucose](https://www.labri.fr/perso/lsimon/research/glucose/), more specifically [Glucose 4.2.1](https://github.com/audemard/glucose/releases/tag/4.2.1). The source code is compiled using:

```
cmake .
make
```

This example contains a compiled UNIX binary of the Glucose solver. For optimal experience, we encourage the user to compile the SAT solver themselves. Note that the solver, as well as the Python script, are assumed to work on UNIX-based systems. In case you prefer using Windows, we recommend to use WSL.

## Documentation

### Problem description
Hitori is a logic puzzle similar to Sudoku. Initially, you are given an $n \times n$ grid where every cell contains a number. The game is played by eliminating (blacking out) squares, so in the end the grid satisfies the following rules:
- no row or column can have more than one occurrence of any given number
- black cells cannot be horizontally or vertically adjacent, although they can be diagonal to one another.
- the remaining numbered cells must be all connected to each other, horizontally or vertically.

More information about the game can be found [online](https://en.wikipedia.org/wiki/Hitori)

An example of a valid input format is:
```
1 2 2
3 3 1
3 1 1
```
where each number represents the value of a cell in the grid. Note that there must be the same number of elements in each row and column.

One of the valid solutions for the instance above is:
```
1 2 #
# 3 1
3 1 #
```
where `#` means that the given cell is blacked out.

### Encoding
Let $C = \lbrace (i, j) \mid 0 \le i, j < n \rbrace$ be the set of cells in the $n \times n$ grid and the number inside them $a_{i, j}$ the number written in cell $c =(i, j)$
The problem is encoded using two sets of variables:
- $White_c$ means that cell $c$ is white. If $White_c$ is false the cell is black.
- $Level_c^l$ represents whether the cell $c$ is on a level $l$ where $l = 0, ... \text{max_level}$ and $\text{max_level} = n^2 - 1$

Each variable is an integer
- $White_c$ has IDs $1 \dots n^2$
- $Level_c^l$ has IDs $n^2 + 1 \dots n² + (\text{max_level}+1)·n² = n^4 + n^2$

#### Rules
First let $N_c = \lbrace c'= (i', j') \in C \mid |i' - i| + |j' - j| = 1 \rbrace$ be the set of cells $c'$ which are neighbours with the cell $c$.

- **One number in each row and column:**
$$\bigwedge_{\substack{c \ne c' \\ c, c' \text{ in the same row or column} \\ a_c = a_{c'}}} (\neg White_c \lor \neg White_{c'})$$

- **No neighbouring black cells:**
$$\bigwedge_{\substack {c \ne c',\\ c' \in N_c}} (White_c \lor White_{c'})$$

- **Connectivity:**
Exactly one cell is on level zero and every other white cell on level $l$ must have a neighbour on level $l-1$. From an arbitrary $white$ cell following the neighbour nodes you can always get to the $0 \ level\  node$.

    - At least one cell on level 0:
    $$\bigvee_{c \in C} Level_c^0$$

    - At most one cell on level 0:
     $$\bigwedge_{c \ne c'} (\neg Level_c^0 \lor \neg Level_{c'}^0)$$

    - Only white cells can be on a level:
    $$\bigwedge_{c \in C} \bigwedge_{l=0}^{\text{max_level}} (\neg Level_c^l \lor White_c)$$

    - Every white cell is on at least one level:
    $$\bigwedge_{c \in C} \left(\neg White_c \lor \bigvee_{l=0}^{\text{max_level}} Level_c^l\right)$$

    - Cell on level $l \ge 1$ has a neighbour on level $l-1$:
    $$\bigwedge_{c \in C} \bigwedge_{l=1}^{\text{max_level}} \left(\neg Level_c^l \lor \bigvee_{c' \in N_c} Level_{c'}^{l-1}\right$$

Note that a cell can be on several levels at once. The levels only prove connectivity and are not necessarily shortest distances.

### User documentation

Basic usage:
```python3 src/main.py [-h] [-i INPUT] [-o OUTPUT] [-s SOLVER] [-v {0,1}] [-p {0,1}]```

Command-line options:
* `-h, --help` : Show a help message and exit.
* `-i INPUT, --input INPUT` : The instance file. Default: "instances/input-3by3-SAT.in".
* `-o OUTPUT, --output OUTPUT` : Output file for the DIMACS format (i.e. the CNF formula).
* `-s SOLVER, --solver SOLVER` : The SAT solver to be used.
* `-v {0,1}, --verb {0,1}` :  Verbosity of the SAT solver used.
* `-p {0, 1} --print_variables {0, 1}` : Print out the variables `1` or not `0`.

### Experiments

All instances are in the `instances` folder.

- `input-3by3-SAT.in`: A small satisfiable $3 \times 3$ instance, easy to analyse by hand.
- `input-3by3-UNSAT.in`: A small unsatisfiable $3 \times 3$ instance, easy to analyse by hand.
- `input-25by25-SAT.in`: A satisfiable $25 \times 25$ instance that takes approximately 54s to solve on my machine.

Experiments were run on Apple Macbook Air M5 10-core CPU, 10-core GPU, 24GB Unified Memory. Time was measured by the [glucose](https://github.com/audemard/glucose/) solver.

Each solvable and unsolvable instance differs by only one cell.

| X | Size | Time – Unsolvable [s] | Time – Solvable [s] |
| :---: | :---: | :---: | :---: |
| 1 | $3 \times 3$ | 0.003 | 0.004 |
| 2 | $4 \times 4$ | 0.005 | 0.006 |
| 3 | $6 \times 6$ | 0.016 | 0.018 |
| 4 | $10 \times 10$ | 0.165 | 0.248 |
| 5 | $15 \times 15$ | 1.223 | 1.380 |
| 6 | $20 \times 20$ | 4.855 | 6.497 |
| 7 | $25 \times 25$ | 20.065 | 54.090 |

![A plot of each instance's runtime](Plot_of_calc_time.png)

Looking at the data, we can make a guess that time grows exponentially with respect to the grid size. On grids up to size $15 \times 15$ there is almost no difference between solvable and unsolvable instances. However, on larger grids the solvable instance takes a lot more time to finish as the solver can detect a conflict sooner, than finding a right solution. 