# Reach the Butter: Robot Path Planning with Search

Project for the **Artificial Intelligence** course at Amirkabir University of Technology (2021).

A robot moves on a grid and has to **push pieces of butter onto plates**. The robot can only push butter, never pull it, so a move that looks good locally can leave a piece stuck in a corner. That makes it a nice small planning problem for classical search algorithms.

## The map

The input is a grid of cells, where each number is the cost of stepping on that cell:

| Symbol | Meaning |
|--------|---------|
| `1`, `2`, … | free cell with its movement cost |
| `x` | obstacle |
| `r` | robot start position (e.g. `1r`) |
| `b` | a piece of butter (e.g. `1b`) |
| `p` | a plate (target) (e.g. `2p`) |

Example (`test1.txt`):

```
5	5
2	2	2	2	2
2r	1	1	1	2
2	1	1b	1	2
2	1	x	1	2
2	2	2p	2	2
```

## Algorithms

- **IDS (Iterative Deepening Search)**, in `main.py`: depth-limited DFS with an increasing limit, over states made of the robot position and the butter positions. It finds the shortest plan in number of moves while keeping memory low.
- **A\***, in `astar.py`: a cost-aware search, first for the path the butter has to follow to reach a plate, and then for the robot path needed to get behind the butter and push it. Each cell's number is used as its movement cost.

For each solution, the program prints the sequence of moves (`U`, `D`, `L`, `R`), the total cost and the depth, and draws the grid step by step in the terminal.

## Running

```bash
python main.py     # IDS
python astar.py    # A*
```

The map file is set inside each script (`test1.txt` to `test5.txt`).
