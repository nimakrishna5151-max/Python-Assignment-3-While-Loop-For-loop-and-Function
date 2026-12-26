. Number Guessing Game
•	Step 1: Import random and generate a number from 1 to 10.
•	Step 2: Set the number of attempts to 3.
•	Step 3: Use a while loop to take guesses.
•	Step 4: If the guess is out of range, use continue. No attempt is used.
•	Step 5: If the guess is correct, use break. Otherwise say too high or too low.
•	Step 6: The else block runs only if attempts run out without a break.
import random

secret_number = random.randint(1, 10)
attempts = 3

while attempts > 0:
    guess = int(input("Guess the number (between 1 and 10): "))

    if guess < 1 or guess > 10:
        print("Your guess is out of range. Please guess a number between 1 and 10.")
        continue

    if guess == secret_number:
        print("Congratulations! You guessed the correct number.")
        break
    elif guess > secret_number:
        print("Too high. Try again.")
    else:
        print("Too low. Try again.")

    attempts -= 1
else:
    print("Better luck next time!")
2. Multiplication Table Generator
•	Step 1: Ask the user for a number.
•	Step 2: Loop from 1 to 10 using range(1, 11).
•	Step 3: Print each line with its product.
number = int(input("Enter the number for which you want the multiplication table: "))

for i in range(1, 11):
    print(f"{number} x {i} = {number * i}")
3. BMI Calculator
•	Step 1: Define a function that returns weight divided by height squared.
•	Step 2: Take weight in kg and height in metres.
•	Step 3: Call the function and show the result with 2 decimals.
def calculate_bmi(weight, height):
    return weight / (height ** 2)

weight = float(input("Enter your weight in kg: "))
height = float(input("Enter your height in meters: "))

bmi = calculate_bmi(weight, height)
print(f"Your BMI is: {bmi:.2f}")
4. Upload to GitHub
•	Step 1: Sign in to GitHub and create a new repository.
•	Step 2: Choose Add file, then Upload files.
•	Step 3: Drop in your .py files and README.md.
•	Step 4: Click Commit changes.
