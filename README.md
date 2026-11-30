# Password Strength Analyzer

A Java program that checks how strong a password is and gives suggestions on how to improve it.

## The Problem

A lot of people use passwords that are too short or have common patterns, which makes them easier to guess. I wanted to create a program that helps users see what makes their password weak and what they can do to improve it.

## How It Works

When the program starts, the user can choose between checking a password or generating one.

If they choose to check a password, the program looks at its length, uppercase and lowercase letters, numbers, symbols, and common patterns. Based on these checks, it gives the password a score and rates it as Weak, Medium, or Strong. It also gives suggestions on what to improve.

The password generator creates a random 12-character password using Java's SecureRandom class.

## System Diagram
![System Diagram](DIAGRAM.drawio.png)



## Tech Stack

- Java 21
- Java standard library
- Git and GitHub
- Command-line interface

## How to Run

Make sure Java 21 is installed.

1. Clone the repository:

   `git clone https://github.com/Srivaskumara/Final-project-.git`

2. Open the project folder in a terminal.

3. Compile the program:

   `javac src/PasswordAnalyzer.java`

4. Run the program:

   `java -cp src PasswordAnalyzer`

## Example Output

Checking a password:

```text
Password Strength Analyzer
1. Check password strength
2. Generate a password
Enter your choice: 1
Enter a password: Hello123!
Password length: 9
Password meets the minimum length.
Uppercase: true
Lowercase: true
Numbers: true
Symbols: true
No common patterns found.
Password score: 5
Password strength: Strong
Suggestions:
- No improvements needed based on these checks.
```

Generating a password:

```text
Password Strength Analyzer
1. Check password strength
2. Generate a password
Enter your choice: 2
Generated password: DX6MEm5KmIR7
```

## Roadmap

- [x] Password input
- [x] Password length check
- [x] Character type checks
- [x] Common pattern checks
- [x] Password strength rating
- [x] Suggestions for stronger passwords
- [x] Password generator
- [ ] Common password dictionary
- [ ] Graphical user interface



## Demo

[Link](https://youtu.be/zJWBVKzbk4M)



