# cpp-swap-function-pointers
C++ 
# C++ Swap Using Pointers (Call by Address)

This repository contains a simple C++ program that demonstrates **swapping two variables using pointers**, also known as **call by address**.

## 📌 Program Explanation
- The swap function receives addresses of variables.
- Pointers are used to access and modify the original values.
- The values are successfully swapped inside the function.

## 🧠 Concepts Covered
- Pointers in C++
- Call by address
- Function arguments
- Swapping variables

## 💻 Source Code
```cpp
#include<iostream>
using namespace std;

void swap(int *x, int *y) {
    int temp;
    temp = *x;
    *x = *y;
    *y = temp;
}

int main() {
    int a = 10, b = 48;
    swap(&a, &b);
    cout << a << " " << b << endl;
    return 0;
}
