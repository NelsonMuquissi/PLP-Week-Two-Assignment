# 🐍 Python List Assignment

This repository contains a simple Python script that demonstrates basic list operations as part of an introductory Python assignment.

## 📋 Assignment Tasks

The script performs the following actions:

1. Creates an empty list called `my_list`.
2. Appends the elements: `10`, `20`, `30`, `40`.
3. Inserts the value `15` at the second position (index 1).
4. Extends the list with another list: `[50, 60, 70]`.
5. Removes the last element from the list.
6. Sorts the list in ascending order.
7. Finds and prints the index of the value `30`.

## 💻 Code Example

```python
my_list = []
my_list.append(10)
my_list.append(20)
my_list.append(30)
my_list.append(40)
my_list.insert(1, 15)
my_list.extend([50, 60, 70])
my_list.pop()
my_list.sort()
index_of_30 = my_list.index(30)
print("Index of 30 is:", index_of_30)
print("Final list:", my_list)
