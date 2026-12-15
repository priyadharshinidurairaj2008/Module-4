# 🔤 Dictionary-Python Program to Sort a Dictionary by Keys and Values

This Python program demonstrates how to sort a dictionary:
- Alphabetically by keys
- Alphabetically by values

---

## 🎯 Aim

To write a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order

---

## 🧠 Algorithm

1. **Start the program.**
2. **Define** a dictionary with key-value pairs.
3. **Sort by Keys**:
   - Use `sorted(dictionary.items())`
   - Convert the result to a dictionary using `dict()`
4. **Sort by Values**:
   - Use `sorted(dictionary.items(), key=lambda item: item[1])`
   - Convert the result to a dictionary using `dict()`
5. **Display** the original and sorted dictionaries.
6. **End the program.**

---

## 🧪Program
~~~
dictionary = {'banana': 'yellow', 'apple': 'red', 'grape': 'purple', 'orange': 'orange'}

# Sort by Keys
sorted_by_keys = dict(sorted(dictionary.items()))

# Sort by Values
sorted_by_values = dict(sorted(dictionary.items(), key=lambda item: item[1]))

print("Original Dictionary:", dictionary)
print("Sorted by Keys:", sorted_by_keys)
print("Sorted by Values:", sorted_by_values)
~~~

## Sample Output
<img width="895" height="275" alt="{BEE2AA66-B95D-475C-BF72-AF7171558694}" src="https://github.com/user-attachments/assets/b7938cf6-f33a-4889-b14b-8bdd3b0193b3" />

## Result
Thus, the Python program that sorts a dictionary's keys and values in alphabetical order was written and executed successfully.
