# INTRODUCTION

Every variable in C++ has a scope and a lifetime. Storage classes are keywords that control where a variable can be accessed, how long it stays in memory, and how it behaves during program execution.

**What are Storage Classes?**

A [Storage Class](https://www.tpointtech.com/storage-classes-in-cpp) defines a variable's:

* Scope – where it can be accessed.
* Lifetime – how long it exists.
* Storage behavior – how memory is managed.

Syntax

storage_class data_type variable_name;

**Main Storage Classes in C++**

**1. auto**

The default storage class for local variables inside a function.

auto int x = 10;

**2. register**

Suggests storing a variable in a CPU register for faster access.

register int counter;

**3. static**

Keeps a variable's value throughout the program, even after a function finishes.

static int count = 0;

**4. extern**

Allows a global variable to be shared across multiple C++ files.

extern int total;

**5. mutable**

Allows a class member to be modified even inside a const object.

mutable int visits;

**6. thread_local**

Creates a separate copy of a variable for each thread in a multithreaded program.

thread_local int threadId = 0;

**Conclusion**

Understanding storage classes helps you write cleaner and more efficient C++ programs. They play an important role in memory management, variable visibility, and program performance.