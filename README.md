# Mr_Experto
# My first repository on GitHub
# Age Verification Program

This is a simple Python program that asks the user for:

- Name
- Age
- Nationality

## Features

- Validates age input
- Prevents users under 18 from continuing
- Handles invalid number input using `try` and `except`
- Checks that nationality contains only letters

## How It Works

1. User enters their name
2. Program asks for age
3. If age is under 18:
   - Program displays a warning message
   - Program exits
4. If age is valid:
   - Program asks for nationality
5. Final user information is displayed

## Example

```python
Please enter your name:
Ali

Please enter your age:
22

Please enter your nationality:
Iranian

You are Ali, you are 22 years old, and from Iranian.
