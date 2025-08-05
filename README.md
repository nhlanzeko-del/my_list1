# Python List Operations

This project demonstrates basic list operations in Python, including creating, modifying, and analyzing lists.

## Operations Performed

1. Creates an empty list
2. Appends multiple elements (10, 20, 30, 40)
3. Inserts value 15 at the second position
4. Extends the list with [50, 60, 70]
5. Removes the last element
6. Sorts the list in ascending order
7. Finds and prints the index of value 30

## Code

```python
my_list = []
my_list.extend([10, 20, 30, 40])
my_list.insert(1, 15)
my_list += [50, 60, 70]
my_list.pop()
my_list.sort()
print(my_list.index(30))
