# Exercise 4: Rectangle Properties Calculator

**Difficulty:** MEDIUM
**Estimated Time:** 25 minutes

## Goal
Practice arithmetic operations and understand operator precedence when calculating area and perimeter.

## Description
Create a program that calculates and displays the properties of a rectangle. Given the length and width, you'll calculate both the area and perimeter using the correct formulas.

## Requirements

Your program must:
1. Prompt the user for the rectangle's length
2. Prompt the user for the rectangle's width
3. Calculate the area (length × width)
4. Calculate the perimeter (2 × length + 2 × width)
5. Display both results with clear labels
6. Use `float` data type for decimal precision
7. Display results with 2 decimal places

## Sample Output

```
Rectangle Properties Calculator
================================

Enter length (cm): 15.5
Enter width (cm): 8.2

Rectangle Properties:
---------------------
Length: 15.50 cm
Width: 8.20 cm
Area: 127.10 cm²
Perimeter: 47.40 cm
```

## Formulas

- **Area** = length × width
- **Perimeter** = 2 × length + 2 × width
  - Alternative: 2 × (length + width)

## Hints

- Use `float` for all measurements (length, width, area, perimeter)
- Use `%f` for reading floats with scanf
- Use `%.2f` for displaying floats with 2 decimal places
- For perimeter, use parentheses: `2 * (length + width)` or `2 * length + 2 * width`
- Remember that `*` has higher precedence than `+`

## Steps to Complete

1. Open `exercise_4.c` in Code::Blocks
2. Add comment header
3. Declare four float variables: length, width, area, perimeter
4. Display the program title
5. Prompt for length and read with scanf
6. Prompt for width and read with scanf
7. Calculate area (length * width)
8. Calculate perimeter (use correct formula with parentheses!)
9. Display all values with labels
10. Test with different inputs

## Common Mistakes to Avoid

- **Operator precedence error**: Writing `2 * length + width` instead of `2 * (length + width)`
- Forgetting to use `%.2f` for formatted output
- Using `%d` instead of `%f` for floats
- Not using parentheses in complex calculations
- Forgetting the `&` operator in scanf

## What You'll Learn

- How to work with floating-point arithmetic
- The importance of operator precedence
- How to use parentheses to control calculation order
- How to format decimal output
- How to structure a calculation program

## Testing Your Code

Test with these inputs and verify your results:

| Length | Width | Area  | Perimeter |
|--------|-------|-------|-----------|
| 15.5   | 8.2   | 127.10| 47.40     |
| 10.0   | 5.0   | 50.00 | 30.00     |
| 7.3    | 4.6   | 33.58 | 23.80     |
| 20.5   | 10.8  | 221.40| 62.60     |

Make sure your calculated values match these expected results!

## Challenge (Optional)

Once you complete the basic exercise, try adding:
- Calculate and display the diagonal using: √(length² + width²)
  - Hint: You'll need `#include <math.h>` and the `sqrt()` function
  - Compile with: `gcc exercise_4.c -o exercise_4 -lm`
