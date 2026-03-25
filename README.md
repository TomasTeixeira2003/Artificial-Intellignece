# Bimaru Solver (Artificial Intelligence Project)

This project was developed for the **Artificial Intelligence** (IA) course at LEIC, Instituto Superior Técnico (2022/2023). It consists of an automated solver for the **Bimaru** puzzle (also known as Battleship Solitaire) using advanced search techniques.

## Problem Description

Bimaru is a logic puzzle played on a $10 \times 10$ grid representing an area of the ocean. The objective is to discover the location of a hidden fleet based on row and column counts and occasional hints.

### The Fleet
- 1 Battleship (4 segments)
- 2 Cruisers (3 segments each)
- 3 Destroyers (2 segments each)
- 4 Submarines (1 segment each)

### Rules
* Ships can be oriented horizontally or vertically.
* No two ships can touch each other, even diagonally.
* The numbers alongside the grid indicate how many segments are in that specific row or column.
* Some cells may be pre-filled with hints (Water, Ship Middle, Ship End, etc.).



---

## Implementation & AI Techniques

The solver is implemented in **Python 3.8** and utilizes state-space search algorithms to find the unique solution for any valid puzzle.

### Key Strategies
1.  **Constraint Satisfaction**: Before searching, the solver applies logical deduction rules (e.g., filling rows with 0 counts with water, or completing rows where the count matches remaining empty spaces).
2.  **Depth-First Search (DFS)**: The core algorithm explores the state space by placing ships and backtracking when a constraint is violated.
3.  **Heuristics**: The solver prioritizes placing larger ships first (Battleships and Cruisers) to prune the search tree as early as possible.
4.  **State Management**: Efficient representation of the grid and the remaining fleet to minimize memory usage and processing time.
