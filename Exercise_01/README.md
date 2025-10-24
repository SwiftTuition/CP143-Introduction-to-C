# Exercise 1: Hello World Variations

**Difficulty:** EASY
**Estimated Time:** 15 minutes

## Goal
Practice using `printf` and escape sequences to display formatted text.

## Description
Create a program that displays a welcome message with your personal information. You'll use escape sequences like `\n` (newline) and `\t` (tab) to format the output nicely.

## Requirements

Your program must:
1. Display "Welcome to C Programming!" as a title
2. Display your name on a new line with a tab indentation
3. Display your student number on a new line with a tab indentation
4. Use proper escape sequences for formatting
5. Include a comment header at the top of the file

## Sample Output

```
Welcome to C Programming!
	Name: Thabo Nkosi
	Student Number: 27123456
```

Note: The name and student number should be indented with a tab character.

## Hints

- Use `\n` to move to a new line
- Use `\t` to add a tab indentation
- Remember that `printf` statements can be chained together
- Each `printf` needs to end with a semicolon (`;`)

## Steps to Complete

1. Open `exercise_1.c` in Code::Blocks
2. Add your comment header at the top
3. Include the stdio.h library
4. Write your main function
5. Add printf statements to display the required output
6. Compile and run to test
7. Verify your output matches the format above

## Common Mistakes to Avoid

- Forgetting the semicolon at the end of statements
- Forgetting to include `<stdio.h>`
- Not using escape sequences (typing actual spaces instead of `\t`)
- Forgetting `return 0;` at the end of main

## What You'll Learn

- How to use `printf` for output
- How to use escape sequences (`\n`, `\t`)
- How to structure a basic C program
- How to compile and run a C program

## Testing Your Code

Run your program and check:
- ✅ Title appears on first line
- ✅ Name appears on second line with tab indent
- ✅ Student number appears on third line with tab indent
- ✅ No compilation errors
- ✅ Program runs successfully
