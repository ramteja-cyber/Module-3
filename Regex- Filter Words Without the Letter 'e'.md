# Regex in Python: Filter Words Without the Letter 'e'

## 🎯 Aim
To write a Python program that filters out and returns all elements from a list **that do not contain the letter `'e'`**, using **regular expressions (regex)**.

## 🧠 Algorithm
1. Import the `re` module.
2. Initialize an empty list `l1` to store results.
3. Define a list of words:  
   `items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']`
4. Iterate through each word in the list:
   - Use `re.search(r"e", i)` to check if the word contains `'e'`.
   - If **not**, append the word to `l1`.
5. Print the final filtered list.

## Program

```python
# Regex in Python: Filter Words Without the Letter 'e'

import re

l1 = []
items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']

for i in items:
    if not re.search(r"e", i):
        l1.append(i)

print("Original list:", items)
print("Words without 'e':", l1)
```

## Output

![Question-2 Output](screenshots/Question-2-output.png)

```text
Original list: ['goal', 'new', 'user', 'sit', 'eat', 'dinner']
Words without 'e': ['goal', 'sit']
```

## Result

Thus, the Python program using regular expressions to filter out words containing the letter `'e'` was executed successfully and the output was verified.
