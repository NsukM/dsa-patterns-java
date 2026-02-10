# Data Structures & Algorithms – Java

This repository contains my personal implementations of core data structures
and algorithmic patterns commonly tested in Software Development Engineer
intern, graduate, and junior-level interviews.

The goal of this project is not just to solve problems, but to deeply understand
*why* each solution works, what invariants are maintained, and how time and space
complexity trade-offs affect design decisions.

---

## What’s Covered

The repository is organized by topic and pattern rather than by platform-specific
problem numbers.

### Arrays & Two Pointers
- Two Sum (sorted array)
- Move Zeroes (read/write pointers)
- Remove Duplicates from Sorted Array
- Squares of a Sorted Array
- Container With Most Water

### Strings
- Valid Palindrome
- Longest Substring Without Repeating Characters

### Hash Maps
- Two Sum (unsorted)
- Valid Anagram
- First Unique Character

### Stack & Queue
- Valid Parentheses
- Daily Temperatures
- Queue implemented using stacks

### Linked Lists
- Reverse Linked List
- Cycle Detection (Floyd’s algorithm)

### Trees
- Maximum Depth of Binary Tree
- Invert Binary Tree

### Binary Search
- Binary Search
- Search Insert Position

### Sliding Window
- Maximum Subarray Sum
- Minimum Window Substring

---

## Design Approach

For each solution, I focus on:
- Clear pointer roles and invariants
- Correct handling of edge cases
- Optimal time and space complexity
- Readable, interview-ready Java code

Where applicable, solutions are implemented in-place and avoid unnecessary
auxiliary data structures.

---

## Why This Repository Exists

This project reflects my preparation for real software engineering interviews
and my effort to build strong fundamentals in problem-solving, algorithmic
thinking, and code clarity.

The implementations here are written from first principles and are intended
to be easily explainable in a technical interview setting.

---

## Language & Tools
- Java
- Standard JDK (no external libraries)

---

## How to Run

Each class contains a simple `main` method for local testing.

Example:
```bash
javac -d out src/arrays/MoveZeroes.java
java -cp out arrays.MoveZeroes
