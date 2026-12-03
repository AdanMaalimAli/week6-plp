
# Python Week 6 - Safe Functions

## Files

- safe_tools.py - Contains three safe functions: safe_divide(), safe_number(), and get_field().

- README.md - Provides information about the assignment and explains how the functions handle errors.

## Question: Why can the if check not catch abc on its own?

An if statement can check conditions, but it cannot directly convert text into a number or catch a ValueError when the conversion fails.

The int() function raises a ValueError when the text is not a valid whole number. We use try and except to catch this error and prevent the program from crashing.
