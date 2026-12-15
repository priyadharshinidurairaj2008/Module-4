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
with open("/tmp/story.txt", "w") as f:
    f.write("A boy is playing there.\nThere is a playground.\nAn aeroplane is in the sky.\nThe sky is pink.\nAlphabets and numbers are allowed in the password.")

file = open("/tmp/story.txt", "r")
count = 0

for line in file:
    if line[0] != 'T':
        count += 1

file.close()
print("No of lines not starting with 'T'=", count)
~~~

## Output
<img width="486" height="229" alt="{2A7EAE3A-5FE2-4DAE-94FD-110F2EE60DF8}" src="https://github.com/user-attachments/assets/eadeb359-9085-44e9-9b22-151495d23c1f" />

## Result
Thus, the Python program that counts the number of lines in a text file story.txt that do not start with the alphabet 'T' was written and executed successfully.
