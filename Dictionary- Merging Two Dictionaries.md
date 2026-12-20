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
dict1 = {'a': 10, 'b': 20, 'c': 30}
dict2 = {'b': 50, 'd': 40, 'e': 60}

def merge():
    result = {**dict1, **dict2}
    return result

merged_dict = merge()

print("Merged Dictionary:", merged_dict)
~~~

## Output
<img width="1044" height="488" alt="{0497AF8A-F8BE-4690-83F8-2E63D9DF0430}" src="https://github.com/user-attachments/assets/3884e1a4-29c8-44cd-93c8-b6e69704a4ce" />

## Result
The program was executed successfuly.
