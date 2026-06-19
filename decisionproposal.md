# Custom Template Library (CTL)
## Technical Design Proposal

---

## 1. Summary

Custom Template Library (CTL) is a C++ STL-inspired generic container framework designed to provide reusable and type-safe data structures.

The library implements custom **DynamicArray**, **LinkedList**, and **HashMap** containers with manual memory management, iterator support, and optimized performance strategies.

---

## 2. Objectives

- Build reusable containers using C++ templates
- Provide STL-like APIs and iterator support
- Implement efficient memory management
- Maintain optimized time complexity
- Support extensible container design

### Template Design

Templates allow containers to support multiple data types using a single implementation while maintaining compile-time type safety.

---

# 3. API Specification

---

# DynamicArray<T>

| Category | Methods | Complexity |
|---|---|---|
| Constructors | DynamicArray(), DynamicArray(size,value), DynamicArray(first,last), Copy Constructor, operator=(), Destructor | O(1), Fill/Copy: O(n) |
| Insert | push_back(), insert() | O(1) amortized, O(n) |
| Delete | pop_back(), erase(), clear() | O(1), O(n) |
| Access | operator[](), at(), front(), back() | O(1) |
| Capacity | size(), capacity(), empty() | O(1) |
| Traversal | begin(), end() | O(1) |

---

# LinkedList<T>

| Category | Methods | Complexity |
|---|---|---|
| Constructors | LinkedList(), Copy Constructor, operator=(), Destructor | O(1), Copy: O(n) |
| Insert | push_front(), push_back(), insert() | O(1), O(1), O(n) |
| Delete | pop_front(), pop_back(), erase(), clear() | O(1), O(n) |
| Access | front(), back() | O(1) |
| Search | search() | O(n) |
| Capacity | size(), empty() | O(1) |
| Traversal | begin(), end() | O(1) |

---

# HashMap<Key, Value, Hash>

| Category | Methods | Complexity |
|---|---|---|
| Constructors | HashMap(), Copy Constructor, operator=(), Destructor | O(1), Copy: O(n) |
| Insert | insert(key,value) | O(1) average, O(n) worst |
| Delete | erase(key) | O(1) average, O(n) worst |
| Search | find(), contains() | O(1) average, O(n) worst |
| Access | operator[] | O(1) average |
| Capacity | size(), empty(), loadFactor() | O(1) |
| Traversal | begin(), end() | O(1) |

---

# 4. Design Decisions

## Iterator Design

Containers provide `begin()` and `end()` methods to separate traversal logic from internal storage and enable STL-like iteration.

---

# DynamicArray Design

- Uses contiguous heap memory for fast random access.
- Capacity increases by **1.5x** during resizing.

Reason:

This balances memory usage and performance. It reduces unused memory compared to larger growth factors while maintaining amortized O(1) insertion.

- Supports parameterized and range constructors for STL-like initialization.
- Initial capacity is **4**.

Reason:

Initial capacity of 4 provides a small usable memory buffer while avoiding unnecessary memory allocation for small containers.

---

# LinkedList Design

- Implemented as a singly linked list.
- Maintains both head and tail pointers.
- Tail pointer improves end insertion from O(n) to O(1).
- Doubly linked list was avoided to reduce extra memory overhead.

---

# HashMap<Key, Value, Hash> Design

Uses template-based hash policy:

```cpp
HashMap<Key, Value, Hash>
```

This allows users to provide custom hash functions for user-defined key types.

---

## Collision Handling

### Decision:

Separate chaining is used for collision resolution.

### Reason:

- Similar to STL unordered_map design
- Handles high collision scenarios efficiently
- Avoids clustering problems
- Provides stable node-based storage

---

# Load Factor

Maximum load factor:

```cpp
0.75
```

### Reason:

Balances memory usage and collision reduction by preventing long chains while avoiding unnecessary rehashing.

When load factor exceeds 0.75, the bucket array grows and all existing keys are rehashed into new bucket positions.

---

# Initial Bucket Capacity

HashMap starts with bucket capacity:

```cpp
8
```

### Reason:

Initial capacity of 8 provides a balance between memory usage and collision reduction.

It gives enough bucket positions for small datasets to distribute keys effectively without allocating excessive unused memory.

---

# Memory Management

Implements the **Rule of Three**:

- Destructor
- Copy Constructor
- Copy Assignment Operator

This ensures:

- Deep copying
- Safe resource ownership
- Prevention of memory leaks

---

# Internal Representation

## DynamicArray<T>

Uses contiguous heap memory where elements are stored sequentially.

Maintains:

- Data pointer
- Current size
- Capacity

to manage dynamic resizing efficiently.

---

## LinkedList<T>

Uses node-based heap allocation.

Each node contains:

- Data
- Pointer to next node

The container maintains head and tail pointers for efficient operations.

---

## HashMap<Key, Value, Hash>

Uses a bucket array where each bucket points to a chain of key-value nodes.

Collisions are handled using separate chaining by storing multiple entries having the same hash index inside the bucket chain.

---

# Conclusion

CTL provides an STL-inspired generic container library built using templates, iterators, hashing abstraction, and efficient memory management.

The design ensures scalability, type safety, and optimized performance while maintaining reusable and extensible container architecture.