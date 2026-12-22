# 01. Two Sum

## Problem Information

| Property | Details |
|----------|---------|
| Day | 001 |
| Platform | LeetCode |
| Problem Number | 1 |
| Difficulty | Easy |
| Language | Java |
| Topic | Array, HashMap |

[Practice Question](https://leetcode.com/problems/two-sum/)

## Problem Statement

Given an integer array and a target value, find two
distinct elements whose sum equals the target.
Return their indices.

## Examples

| Input | Target | Output |
|-------|--------|--------|
| [2,7,11,15] | 9 | [0,1] |
| [3,2,4] | 6 | [1,2] |
| [3,3] | 6 | [0,1] |

## Approach - HashMap

1. Create an empty HashMap.
2. Traverse the array.
3. Calculate the required complement.
4. Check whether the complement exists in the map.
5. If found, return both indices.
6. Otherwise, store the current element and index.

## Complexity Analysis

| Approach | Time | Space |
|----------|------|-------|
| Brute Force | O(n²) | O(1) |
| HashMap | O(n) average | O(n) |

## Concepts Learned

- Array Traversal
- HashMap
- Complement Search
- Time and Space Complexity

## Solution

[View Java Code](./Solution.java)

## Author

Asif Raja