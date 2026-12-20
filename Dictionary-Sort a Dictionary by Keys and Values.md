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
# Define a dictionary
my_dict = {'c': 30, 'a': 10, 'd': 40, 'b': 20}

# Sort dictionary by keys
sorted_by_keys = dict(sorted(my_dict.items()))

# Sort dictionary by values
sorted_by_values = dict(sorted(my_dict.items(), key=lambda item: item[1]))

# Display the dictionaries
print("Original Dictionary:", my_dict)
print("Dictionary Sorted by Keys:", sorted_by_keys)
print("Dictionary Sorted by Values:", sorted_by_values)
~~~

## Sample Output
<img width="1075" height="496" alt="{DC7CEB17-FFC4-400C-801E-4FA8A1CF07F4}" src="https://github.com/user-attachments/assets/f8a18106-d4c1-4778-95ac-641cafa9c8ed" />

## Result

The program was executed successfully.
