# Student Dictionary BST

A console-based Student Dictionary application implemented using a Binary Search Tree (BST) in C. The project allows users to manage student records efficiently while demonstrating fundamental Data Structures and Algorithms concepts such as trees, recursion, and dynamic memory allocation.

## Features

- Insert a student record
- Search for a student by ID
- Delete a student record
- Display all students (Inorder Traversal)
- Find the minimum student ID
- Find the maximum student ID
- Calculate the height of the tree
- Recursive tree operations

## Technologies Used

- C Programming
- Binary Search Tree (BST)
- Recursion
- Dynamic Memory Allocation
- GCC Compiler

## Project Structure

```text
Student-Dictionary-BST/
│
├── src/
│   ├── main.c
│   ├── bst.c
│   └── bst.h
│
├── data/
│   └── students.txt
│
├── README.md
├── Makefile
└── .gitignore
```

## Student Record Structure

Each student record contains:

```c
typedef struct Node
{
    int id;
    char name[50];
    char department[50];

    struct Node *left;
    struct Node *right;

} Node;
```

## BST Operations

### Insert

Adds a new student record into the Binary Search Tree.

### Search

Finds a student using the student ID.

### Delete

Removes a student record from the tree while maintaining BST properties.

### Traversal

Displays all student records in sorted order using Inorder Traversal.

### Find Minimum

Returns the student with the smallest ID.

### Find Maximum

Returns the student with the largest ID.

### Height

Calculates the height of the Binary Search Tree.

## How to Compile

Using GCC:

```bash
gcc src/main.c src/bst.c -o bst
```

## How to Run

```bash
./bst
```

Or using Makefile:

```bash
make bst
make run
```

## Sample Menu

```text
===== STUDENT DICTIONARY =====

1. Insert Student
2. Search Student
3. Delete Student
4. Display Students
5. Height
6. Minimum
7. Maximum
8. Exit

Enter choice:
```

## Learning Outcomes

This project helped me understand:

- Binary Search Tree implementation
- Recursive algorithms
- Dynamic memory allocation in C
- Searching and sorting concepts
- Tree traversal techniques
- Data structure optimization

## Future Improvements

- Save records to file
- Load records from file
- Update student information
- Search students by name
- Visual representation of BST
- Balance the tree using AVL Tree concepts

## Author

Piyula

Computer Science Undergraduate
University of Colombo School of Computing (UCSC)
