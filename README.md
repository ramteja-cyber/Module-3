## S Ramteja Pitani (Module-3)


---

# 1. List Operations in Python: Sum of List Items

## 🎯 Aim
To write a Python program that calculates the **sum of all elements** in a list.

## 🧠 Algorithm
1. Define a list of numbers.
2. Use Python’s built-in `sum()` function to calculate the total.
3. Print the result.

## Program

```python
# List Operations in Python: Sum of List Items

numbers = [10, 20, 30, 40, 50]
total = sum(numbers)

print("List:", numbers)
print("Sum of list items:", total)
```

## Output

```text
List: [10, 20, 30, 40, 50]
Sum of list items: 150
```

## Result

Thus, the Python program to calculate the sum of all elements in a list using `sum()` was executed successfully and the output was verified.

---

# 2. Regex in Python: Filter Words Without the Letter 'e'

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

```text
Original list: ['goal', 'new', 'user', 'sit', 'eat', 'dinner']
Words without 'e': ['goal', 'sit']
```

## Result

Thus, the Python program using regular expressions to filter out words containing the letter `'e'` was executed successfully and the output was verified.

---

# 3. Module-3
# 🧹 Strings-Remove Nth Index Character from a String

## 🎯 Aim
To write a Python program that accepts a string and removes the character at a specified index.

## 🧠 Algorithm
1. Define a function named `remove` that takes the input string as an argument.
2. Read the index `n` from the user input.
3. Initialize an empty string `a` to store the new string.
4. Iterate over each index of the string using a `for` loop.
5. Check if the current index `i` is not equal to `n`.
6. If `i != n`, append the character at index `i` to string `a`.
7. After the loop, return the modified string `a`.
8. Print the final result.

## Program

```python
# Strings - Remove Nth Index Character from a String

def remove(s):
    n = int(input("Enter the index to remove: "))
    a = ""
    for i in range(len(s)):
        if i != n:
            a += s[i]
    return a

text = input("Enter a string: ")
modified = remove(text)
print("Modified string:", modified)
```

## Output

```text
Enter a string: Python
Enter the index to remove: 2
Modified string: Pyhon
```

## Result

Thus, the Python program to remove the character at the nth index from a user-supplied string was executed successfully and the output was verified.

---

# 4. Strings-Palindrome Check in Python (Without Built-in Functions)

## 🎯 Aim
To write a Python program to check whether the string `"google"` is a **palindrome** or not, without using built-in palindrome checking functions.

## 🧠 Algorithm
1. Assign the string `"google"` to a variable.
2. Reverse the string manually using slicing (`[::-1]`).
3. Compare the original string with the reversed string.
   - If they are equal, print that the string is a palindrome.
   - Otherwise, print that it is not a palindrome.
4. Execute the program.

## Program

```python
# Strings - Palindrome Check in Python (Without Built-in Functions)

text = "google"
reversed_text = text[::-1]

print("Original string:", text)
print("Reversed string:", reversed_text)

if text == reversed_text:
    print(f'"{text}" is a palindrome.')
else:
    print(f'"{text}" is not a palindrome.')
```

## Output

```text
Original string: google
Reversed string: elgoog
"google" is not a palindrome.
```

## Result

Thus, the Python program to check whether the string `"google"` is a palindrome using slicing was executed successfully and the output was verified.

---

# 5. Tuple in Python: Check Element Existence

## 🎯 Aim
To write a Python program that checks if the element `'n'` and the element `8` exist within a given tuple.

## 🧠 Algorithm
1. Define a tuple `x` with some letters and numbers.
2. Use the `in` operator to check if the string `'n'` exists within the tuple.
3. Use the `in` operator to check if the integer `8` exists within the tuple.
4. Print the results.

## Program

```python
# Tuple in Python: Check Element Existence

x = ('p', 'y', 't', 'h', 'o', 'n', 1, 2, 3, 5)

print("Tuple:", x)
print("Is 'n' in tuple?", 'n' in x)
print("Is 8 in tuple?", 8 in x)
```

## Output

```text
Tuple: ('p', 'y', 't', 'h', 'o', 'n', 1, 2, 3, 5)
Is 'n' in tuple? True
Is 8 in tuple? False
```

## Result

Thus, the Python program to check the existence of `'n'` and `8` in a tuple using the `in` operator was executed successfully and the output was verified.
