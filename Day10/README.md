# Day 10: Hoof It

## Problem Description
**Part 1:** You have a topographic map of heights 0-9. Find "trailheads" (0) and count how many height-9 positions can be reached from each trailhead via a valid hiking path (increasing height by exactly 1 per step).

**Part 2:** Instead of counting reachable 9s, calculate the rating of each trailhead, which is the number of distinct hiking trails (paths) that lead to a 9.

## Solution Approach
- **Part 1:** BFS
- **Part 2:** DFS / Iterative Stack
