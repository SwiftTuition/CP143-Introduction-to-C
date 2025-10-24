# Exercise 2: Simple Calculator

**Difficulty:** EASY
**Estimated Time:** 20 minutes

## Goal
Practice using `scanf` for input, variables for storage, and arithmetic operators for calculations.

## Description
Create a program that acts as a simple calculator. It will ask the user for two numbers, then display the sum, difference, and product of those numbers.

## Requirements

Your program must:
1. Prompt the user to enter the first number
2. Use `scanf` to read the first number into a variable
3. Prompt the user to enter the second number
4. Use `scanf` to read the second number into a variable
5. Calculate the sum, difference, and product
6. Display all three results with clear labels
7. Include proper comment header

## Sample Output

```
Enter first number: 45
Enter second number: 12

Results:
Sum: 57
Difference: 33
Product: 540
```

## Hints

- Declare three `int` variables: `num1`, `num2`, and `result`
- Remember to use `&` before the variable name in `scanf`: `scanf("%d", &num1);`
- You can store each calculation in the `result` variable and display it
- Use `%d` format specifier for integers in both `scanf` and `printf`

## Steps to Complete

1. Open `exercise_2.c` in Code::Blocks
2. Add comment header
3. Declare your variables (num1, num2, result)
4. Prompt for first number and use scanf
5. Prompt for second number and use scanf
6. Calculate sum and display it
7. Calculate difference and display it
8. Calculate product and display it
9. Compile and test with different numbers

## Common Mistakes to Avoid

- Forgetting the `&` operator in scanf (this causes a segmentation fault!)
- Using the wrong format specifier
- Not initializing variables
- Declaring variables in the middle of code instead of at the top

## What You'll Learn

- How to use `scanf` to get user input
- How to work with integer variables
- How to perform basic arithmetic operations
- The importance of the `&` operator in scanf

## Testing Your Code

Test with these inputs:
- ✅ 45 and 12 (should give: 57, 33, 540)
- ✅ 100 and 50 (should give: 150, 50, 5000)
- ✅ 7 and 3 (should give: 10, 4, 21)
- ✅ 0 and 5 (should give: 5, -5, 0)

Make sure your program handles all test cases correctly!
