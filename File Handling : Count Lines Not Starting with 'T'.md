# File Handling in Python: Count Lines Not Starting with 'T'

## 🎯 Aim
To write a Python program that counts the number of lines in a text file `story.txt` that do **not** start with the alphabet `'T'`.

## 🧠 Algorithm
1. Open the file `story.txt` in **read mode**.
2. Initialize a counter `count` to zero.
3. Iterate through each line of the file:
   - Check if the first character of the line is **not** `'T'`.
   - If the line does not start with `'T'`, increment the `count` by 1.
4. After processing all lines, print the `count` value, which represents the number of lines that do not start with `'T'`.

## 🧾 Program
~~~
count = 0

file = open("story.txt", "r")

for line in file:
    if not line.startswith('T'):
        count += 1

file.close()

print("Number of lines not starting with T:", count)
~~~

## Output
<img width="1049" height="565" alt="{01372E04-4ED1-49A8-A3E4-CB69E46A1FF6}" src="https://github.com/user-attachments/assets/65dfc6a9-ce3e-4e73-8a13-9101b756a623" />

## Result

The program was executed successfully. 
