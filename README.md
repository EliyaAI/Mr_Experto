# Mr_Experto
# My first repository on GitHub
# Age Verification Program

name = input("Please enter your name:\n")
print(f"Thanks {name}")

# age section 
while True:
    try:
        age = int(input("Please enter your age:\n"))
        if age < 18:
            print("Under 18 cannot continue. Exiting the program.")
            exit()  # stop de program 
        break  # If age >= 18, the loop ends.
    except ValueError:
        print("It's not correct, please enter a number.")

# nationality section 
while True:
    nationality = input("Please enter your nationality:\n")
    if nationality.isalpha():
        break
    else:
        print("Enter text only.")

print(f"You are {name}, you are {age} years old, and from {nationality}.")
