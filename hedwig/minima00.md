# Local Minima - 0x00
> Come for the code, stay because you're stuck.

- [Problem Set] (#problem-set)
- [Submission] (#submission)

## Problem Set

### 99 Bottles
Create a program that prints out every line to the song "99 bottles of beer on the wall."

- Do not use a list for all of the numbers, and do not manually type them all in. Use a built in function instead.
- Besides the phrase "take one down," you may not type in any numbers/names of numbers directly into your song lyrics.
- Remember, when you reach 1 bottle left, the word "bottles" becomes singular.

Output
```
99 bottles of beer on the wall, 99 bottles of beer.
Take one down and pass it around, 98 bottles of beer on the wall.

98 bottles of beer on the wall, 98 bottles of beer.
Take one down and pass it around, 97 bottles of beer on the wall.

...

2 bottles of beer on the wall, 2 bottles of beer.
Take one down and pass it around, 1 bottle of beer on the wall.

1 bottle of beer on the wall, 1 bottle of beer.
Take one down and pass it around, no more bottles of beer on the wall.

No more bottles of beer on the wall, no more bottles of beer.
Go to the store and buy some more, 99 bottles of beer on the wall.
```

### Magic 8 Ball
Simulate a magic 8-ball.

- Allow the user to enter their question.
- Display an in progress message(i.e. "thinking").
- Create 20 responses, and show a random response
- Allow the user to ask another question or quit.

Output
```
================================
          MAGIC 8 BALL
================================

Enter your question: Will I become a great programmer?

Thinking...

Magic 8 Ball says:
"Without a doubt."

Ask another question? (y/n): n

Thanks for playing!
```

### Pythagorean Triples Checker

If you do not know how basic right triangles work, read [this article on Wikipedia.] (https://en.wikipedia.org/wiki/Pythagorean_theorem)

- Allows the user to input the sides of any triangle in any order.
- Return whether the triangle is a Pythagorean Triple or not.
- Loop the program so the user can use it more than once without having to restart the program.

```
================================
    PYTHAGOREAN TRIPLES CHECKER
================================

Enter the three sides of a triangle.

Side 1: 3
Side 2: 5
Side 3: 4

Result: 3, 4, 5

This IS a Pythagorean Triple!

Check another triangle? (y/n): n

Goodbye!
```

### Rock Paper Scissors
Create a rock-paper-scissors game.

- Ask the player to pick rock, paper or scissors.
- Have the computer chose its move.
- Compare the choices and decide who wins.
- Print the results.
- Give the player the option to play again.
- Keep a record of the score (e.g. Player: 3 / Computer: 6).

```
================================
       ROCK PAPER SCISSORS
================================

Choose your move:
1. Rock
2. Paper
3. Scissors

Your choice: Rock

Computer chose: Scissors

You win! Rock crushes Scissors.

--------------------------------
Score:
Player:   1
Computer: 0
Draws:    0
--------------------------------

Play again? (y/n): n

Thanks for playing!
```

### Palindrome Checker
The program determines whether it reads the same forward and backward.

- Uppercase vs lowercase.
- Spaces and punctuation.
- Empty strings.
- Single-character strings.

Output
```
================================
       PALINDROME CHECKER
================================

Enter a word or phrase: Never odd or even

Original: Never odd or even
Processed: neveroddoreven

Result: It IS a palindrome!

Check another word? (y/n): y

Enter a word or phrase: Hello World

Original: Hello World
Processed: helloworld

Result: It is NOT a palindrome!

Check another word? (y/n): n

Goodbye!
```

### Change Calculator

Imagine that your friend is a cashier, but has a hard time counting back change to customers.

- Create a program that allows him to input a certain amount of change, and
  then print how many quarters, dimes, nickels, and pennies are needed to make
  up the amount needed.
- Example: if he inputs 1.47, the program will say that he needs 5 quarters, 2 dimes, 0 nickels, and 2 pennies.
- Allow him to type in the amount of money given to him and the price of the item. The program should then tell him the amount of each coin he needs like usual.
- Loop the program back to the top so your friend can continue to use the program without having to close and open it every time he needs to count change.

Output
```
================================
         CHANGE CALCULATOR
================================

Enter the amount: $1.47

Change required: $1.47

Quarters: 5
Dimes:    2
Nickels:  0
Pennies:  2

Total coins: 9

Calculate again? (y/n): n

Goodbye!
```

### Multiplication Table

Create a program that prints out a multiplication table for the numbers 1 through 9.

- It should include the numbers 1 through 9 on the top and left axes, and it should be relatively easy to find the product of two numbers.
- Do not simply write out every line manually (i.e., don't use `print('7 14 21 28 35 49 56 63')`).
- As your products get larger, your columns will start to get crooked from the
  number of characters on each line. Clean up your table by evenly spacing
  columns so it is very easy to find the product of two numbers.
- Allow the user to choose a number to change the size of the table (so if they type in 12, the table printed out should be a 12x12 multiplication table).

Output
```
================================
       MULTIPLICATION TABLE
================================

     1  2  3  4  5  6  7  8  9
   --------------------------------
1  | 1  2  3  4  5  6  7  8  9
2  | 2  4  6  8 10 12 14 16 18
3  | 3  6  9 12 15 18 21 24 27
4  | 4  8 12 16 20 24 28 32 36
5  | 5 10 15 20 25 30 35 40 45
6  | 6 12 18 24 30 36 42 48 54
7  | 7 14 21 28 35 42 49 56 63
8  | 8 16 24 32 40 48 56 64 72
9  | 9 18 27 36 45 54 63 72 81

Goodbye!
```

### Fibonacci Sequence

If you do not know about the Fibonacci Sequence, read about it [here](https://en.wikipedia.org/wiki/Fibonacci_number).

- Define a function that allows the user to find the value of the nth term in the sequence.
- To make sure you've written your function correctly, test the first 10 numbers of the sequence.
- You can assume either that the first two terms are 0 and 1 or that they are both 1.

Output
```
================================
        FIBONACCI SEQUENCE
================================

Enter the term number (n): 10

First 10 Fibonacci numbers:

0, 1, 1, 2, 3, 5, 8, 13, 21, 34

The 10th Fibonacci number is: 34

Calculate another term? (y/n): n

Goodbye!
```

### Higher Lower Guessing Game

Create a simple game where the computer randomly selects a number between 1 and 100 and the user has to guess what the number is.

- After every guess, the computer should tell the user if the guess is higher or lower than the answer.
- When the user guesses the correct number, print out a congratulatory message.
- Add an introductory message that explains to the user how to play your game.
- In addition to the congratulatory message at the end of the game, also print out how many guesses were taken before the user arrived at the correct answer.
- At the end of the game, allow the user to decide if they want to play again (without having to restart the program).

Output
```
================================
      HIGHER LOWER GAME
================================

I'm thinking of a number between 1 and 100.
Can you guess it?

Enter your guess: 50

Too high! Try a lower number.

Enter your guess: 25

Too low! Try a higher number.

Enter your guess: 40

Too low! Try a higher number.

Enter your guess: 45

Too high! Try a lower number.

Enter your guess: 42

Congratulations! You guessed the correct number!

Number: 42
Total guesses: 5

Play again? (y/n): n

Thanks for playing!
```


### Dice Rolling Simulator

By using the random module, Python can do things like pseudo-random number generation.

- Allow the user to input the amount of sides on a dice and how many times it should be rolled.
- Your program should simulate dice rolls and keep track of how many times each number comes up (this does not have to be displayed).
- Finally, print out how many times each number came up.
- Adjust your program so that if the user does not type in a number when they need to, the program will keep prompting them to type in a real number until they do so.
- Put the program into a loop so that the user can continue to simulate dice rolls without having to restart the entire program.
- In addition to printing out how many times each side appeared, also print out
  the percentage it appeared. If you can, round the percentage to 4 digits
  total OR two decimal places.

Output
```
================================
       DICE ROLL SIMULATOR
================================

Enter the number of sides: 6
Enter the number of rolls: 100

Rolling dice...

================================
             RESULTS
================================

Face       Occurrences    Percentage
------------------------------------
1              15           15.00%
2              18           18.00%
3              12           12.00%
4              20           20.00%
5              17           17.00%
6              18           18.00%
------------------------------------

Total rolls: 100

Simulation complete!

Simulate again? (y/n): n

Goodbye!
```

## Submission

All participants are required to submit their solutions through GitHub. Please
follow the repository structure and naming conventions outlined below to ensure
consistency and ease of evaluation.

### 1. Repository Creation
- Create a **public GitHub repository** named `local-minima`.
- All your problem solutions must be submitted within this repository.
- Ensure that the repository is accessible for evaluation.

### 2. File Naming Convention
- Each problem solution must be saved as a separate source file.
- Name the files sequentially, corresponding to the problem number:
  - `01.c`
  - `02.c`
  - `03.c`
  - `04.c`
  - And so on.

### 3. Multiple Files and Additional Assets
- If a solution requires additional source files, libraries, resources, or
  other assets beyond a single source file, create a **separate directory for
  that specific problem**.
- Keep all files and assets related to that problem within its respective directory.
- Ensure that the directory is named according to the corresponding problem number.

### 4. General Submission Requirements
- Maintain a clean and organized repository structure.
- Ensure that your source code is readable and properly formatted.
- Include all necessary files required to compile and execute your solutions.
- Avoid including unrelated files or unnecessary assets.

### 5. Final Submission
- Verify that all solutions are committed and pushed to your GitHub repository.
- Submit your GitHub repository link through the designated submission channel.

