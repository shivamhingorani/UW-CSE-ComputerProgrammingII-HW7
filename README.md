# Assignment 7 — 20 Questions

**Course:** CSE 143: Computer Programming II  
**Institution:** University of Washington  
**Language:** Java

---

## Overview

Implements a binary **question tree** game of 20 Questions that learns from user feedback over time. The tree is backed by `QuestionNode`, a simple binary tree node storing a string (either a yes/no question or a leaf answer). The game is managed by `QuestionTree`.

### How It Works

**Playing:** The program traverses the tree top-down. At each internal node it asks the stored question; a "yes" answer goes left, "no" goes right. At a leaf it guesses the object. If wrong, it asks the user for the correct object and a question that distinguishes it, then inserts a new internal node.

**Learning:** When the program guesses incorrectly, the old leaf is replaced by a new `QuestionNode` containing the distinguishing question, with the new object on the correct branch and the old guess on the other.

**Persistence:** The tree can be serialized to and deserialized from a text file using a preorder (question-first) format, enabling the game to retain knowledge across sessions.

### Key Classes

| Class | Role |
|---|---|
| `QuestionNode` | Binary tree node: holds a string and left/right children |
| `QuestionTree` | Manages gameplay, learning (tree mutation), and file I/O |

---

## Repository Structure

```
(7) 20 Questions/
├── README.md       ← you are here
└── src/            ← private submodule (source code + test suite + score report)
```

> **Academic integrity:** Source code is kept private to protect UW CSE 143 course materials. Contact me directly for access.
