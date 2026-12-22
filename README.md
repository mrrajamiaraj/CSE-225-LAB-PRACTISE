# CSE 225: data structures lab work

C++ exercises from the Data Structures and Algorithms lab at North South University, spring 2024. Each folder is one lab, with the class in its own `.h` and `.cpp` files and a `main.cpp` that uses it.

| Lab | Topic |
|---|---|
| 01–03 | Pointers, dynamic arrays, classes, operator overloading |
| 04 | Unsorted list on an array |
| 05 | Sorted list on an array, with a time-stamp class |
| 06 | Unsorted linked list |
| 07 | Sorted linked list |
| 08, 10 | Stack |
| 09, 11 | Queue |
| 12 | Recursion exercises |
| 13 | Binary search tree |
| 14 | Heap and priority queue |
| 15 | Graph |

To run one, compile `main.cpp`; it includes the class files itself.

```bash
cd "Lab Manuals/Lab 13"
g++ -std=c++17 main.cpp -o lab13
./lab13
```

Lab 07 also needs its second file: `g++ -std=c++17 main.cpp TimeStamp.cpp -o lab07`.
