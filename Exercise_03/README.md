# Exercise 3: Personal Information Display

**Difficulty:** MEDIUM
**Estimated Time:** 25 minutes

## Goal
Work with multiple data types (`int`, `float`, `char`) and their corresponding format specifiers.

## Description
Create a program that asks for personal information using different data types, then displays that information in a nicely formatted way. You'll work with integers, floating-point numbers, and characters.

## Requirements

Your program must:
1. Ask for the user's age (integer)
2. Ask for the user's height in meters (floating-point)
3. Ask for the user's first initial (single character)
4. Display all information with proper formatting
5. Use correct format specifiers for each data type
6. Display height with 2 decimal places

## Sample Output

```
Enter your age: 21
Enter your height in meters: 1.75
Enter your first initial: T

Your Information:
-----------------
Initial: T
Age: 21 years
Height: 1.75 m
```

## Hints

- Use `int` for age
- Use `float` for height
- Use `char` for initial
- Format specifiers:
  - `%d` for int
  - `%f` for float (use `%.2f` for 2 decimal places)
  - `%c` for char
- Remember the `&` operator in scanf for all variables
- For char input, you might want to use `scanf(" %c", &initial);` (note the space before %c)

## Steps to Complete

1. Open `exercise_3.c` in Code::Blocks
2. Add comment header
3. Declare three variables: age (int), height (float), initial (char)
4. Prompt for age and read with scanf
5. Prompt for height and read with scanf
6. Prompt for initial and read with scanf
7. Display the formatted header
8. Display all three pieces of information with labels
9. Test with different inputs

## Common Mistakes to Avoid

- Using wrong format specifier (e.g., `%d` for a float)
- Forgetting the space before `%c` in scanf (can cause issues with leftover newline)
- Not formatting the float to 2 decimal places
- Mixing up which variable goes with which format specifier

## What You'll Learn

- How to work with different data types
- How to use appropriate format specifiers
- How to format floating-point output
- How to read and display character data

## Testing Your Code

Test with these inputs:
- ✅ Age: 21, Height: 1.75, Initial: T
- ✅ Age: 19, Height: 1.82, Initial: S
- ✅ Age: 20, Height: 1.68, Initial: L
- ✅ Age: 22, Height: 1.90, Initial: M

Verify that:
- Height always shows exactly 2 decimal places
- Initial displays as a single character
- Age displays without decimal places
