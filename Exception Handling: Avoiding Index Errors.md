# Exception Handling in Python: Avoiding Index Errors

## 🎯 Aim
To write a Python program that handles an **IndexError** when trying to access an element beyond the available range of a list.

## 🧠 Algorithm
1. Define a list `list1` with some integer elements.
2. Use a **try-except** block:
   - In the `try` block, attempt to access an index that is out of range (e.g., `list1[5]`).
   - In the `except` block, catch the error and print a custom message `"You're out of list range"`.
3. Print the result based on whether the index access succeeds or fails.

## 🧾 Program
~~~
list1 = [10, 20, 30, 40, 50]

try:
    result = list1[5]
    print("Element:", result)

except IndexError:
    print("You're out of list range")
~~~

## Output
<img width="1051" height="507" alt="{F544772D-A554-40FF-9561-A2A981701F61}" src="https://github.com/user-attachments/assets/65226c03-58ef-4448-b2b2-d649930956e0" />

## Result

The program was executed successfully
