## Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges **two dictionaries** and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with some key-value pairs.
2. Define a function `merge()` that merges the two dictionaries using the `**` unpacking operator.
   - The merged result will combine keys from both dictionaries. If a key exists in both, the value from `dict2` will overwrite that from `dict1`.
3. Call the `merge()` function and print the merged dictionary.

## 🧾 Program
~~~
def merge(dict1, dict2):
    res = {**dict1, **dict2}
    return res

dict1 = {'a': 10, 'b': 8}
dict2 = {'d': 6, 'c': 4}

dict3 = merge(dict1, dict2)
print(dict3)
~~~
## Output
<img width="469" height="152" alt="{6B3A3AAC-D0BD-4320-A040-B4ADEA980649}" src="https://github.com/user-attachments/assets/1ef3789d-237f-4aa8-a7ff-7c171006bf94" />

## Result
Thus, the Python program that merges two dictionaries using the ** unpacking operator and combines their key-value pairs was written and executed successfully.
