# Programming Techniques Coursework

C++ coursework assignments from the Programming Techniques course at STU FEI.

The repository contains standalone assignment files focused on C++ language fundamentals, memory management, custom data structures, sorting, STL containers, iterators, exceptions, and object-oriented programming.

## Assignments

### zadanie01 - Basic Functions and Structs

Introductory C++ tasks using functions, references, pointers, structs, enums, arrays, dates, and simple formatted output.

Main topics:

- function overloading
- pointers and references
- structs and enums
- dynamic allocation
- date validation

### zadanie02 - Linked Lists

Exercises focused on singly linked list operations and manual node management.

Main topics:

- linked lists
- node insertion and deletion
- traversal
- dynamic memory
- duplicate detection

### zadanie03 - Sorting and Text Processing

Tasks for sorting numeric arrays, sorting C-style strings, and working with custom list structures.

Main topics:

- sorting algorithms
- C-style strings
- linked lists
- pointer manipulation

### zadanie04 - Custom Comparisons

Sorting and comparison tasks using numeric values and structured data such as product and packing weights.

Main topics:

- custom comparison logic
- structs
- array sorting
- total weight calculations

### zadanie05 - Heap Operations

Heap-related algorithms implemented on arrays.

Main topics:

- binary heaps
- heap insertion
- heap construction
- heap sort
- algorithmic complexity

### zadanie06 - Custom String Class

Implementation of a small custom string class based on dynamically allocated character arrays.

Main topics:

- constructors and destructors
- copy semantics
- dynamic memory
- operator-like string behavior
- class invariants

### zadanie07 - STL Containers

Exercises using common STL containers and text streams.

Main topics:

- `list`
- `queue`
- `stack`
- `map`
- `vector`
- `istringstream`
- simple translation and parsing tasks

### zadanie08 - STL Algorithms

Tasks focused on standard library algorithms, iterators, lists, vectors, and initializer lists.

Main topics:

- iterators
- `initializer_list`
- `algorithm`
- `numeric`
- container traversal

### zadanie09 - Binary Search Trees

Binary search tree tasks with custom exception handling and container-based helpers.

Main topics:

- binary search trees
- tree traversal
- exceptions
- `set`, `map`, `list`, and `vector`

### zadanie10 - Advanced C++ Exercises

Mixed advanced exercises covering classes, containers, ordering, stacks, queues, and edge-case handling.

Main topics:

- classes
- operator behavior
- ordered containers
- queues and stacks
- algorithms
- numeric limits

## Technologies

- C++
- CMake
- STL containers and algorithms

## Build

The assignment files are standalone. To compile one assignment manually:

```bash
g++ -std=c++23 zadanie07.cpp -o zadanie07
```

Run it:

```bash
./zadanie07
```

The local `CMakeLists.txt` can also be adjusted to build a selected assignment while working in an IDE.

## Repository Structure

```text
.
|-- zadanie01.cpp
|-- zadanie02.cpp
|-- zadanie03.cpp
|-- zadanie04.cpp
|-- zadanie05.cpp
|-- zadanie06.cpp
|-- zadanie07.cpp
|-- zadanie08.cpp
|-- zadanie09.cpp
`-- zadanie10.cpp
```

## Notes

- This repository is kept as coursework, not as a single production application.
- Each source file follows the structure and constraints of its original assignment.
- Local IDE folders, build outputs, scratch files, and media attachments are intentionally ignored.
