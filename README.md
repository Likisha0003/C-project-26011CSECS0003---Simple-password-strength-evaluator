Simple Password Strength Evaluator

1. Project Description

The Simple Password Strength Evaluator is a C programming project that checks how strong a password is based on certain rules.

The program evaluates passwords using five criteria:

1. Minimum 8 characters.
2. Contains at least one uppercase letter (A–Z).
3. Contains at least one lowercase letter (a–z).
4. Contains at least one digit (0–9).
5. Contains at least one special character (such as @, #, $, %).

For every password, the program gives a score out of 5 and classifies its strength as Weak, Medium, or Strong.

It also displays the rules that are missing and generates a summary report for all users.

2. Technologies Used

- Programming Language: C
- Concepts Used:
  - Structures ("struct")
  - Arrays
  - Loops
  - Conditional statements
  - String handling functions
  - Character checking using ASCII values

3. Password Strength Classification

Score| Password Strength
0–2| Weak
3–4| Medium
5| Strong

Each satisfied rule adds 1 point to the total score.

4. How to Compile and Run the Program

Step 1: Install a C Compiler

Install GCC (GNU Compiler Collection) on your computer.

Step 2: Open the Terminal

Open the terminal or command prompt in the folder where your C program is saved.

Step 3: Compile the Program

Use the following command:

gcc password.c -o password

Step 4: Run the Program

For Windows:

password.exe

For Linux or macOS:

./password

5. Sample Input

Enter number of users: 3

Enter username: Likisha
Enter password: hello123

Enter username: Supriya
Enter password: Hello@123

Enter username: Deekshitha
Enter password: abc

6. Sample Output

========== PASSWORD REPORT ==========

Username: Likisha
Score: 3/5
Strength: Medium
Missed Rules:
- Uppercase letter
- Special character

Username: Supriya
Score: 5/5
Strength: Strong
Missed Rules:

Username: Deekshitha
Score: 2/5
Strength: Weak
Missed Rules:
- Minimum 8 characters
- Uppercase letter
- Digit
- Special character

========== SUMMARY ==========

Likisha - Medium (3/5)
Supriya - Strong (5/5)
Deekshitha - Weak (2/5)

7. Features

- Checks password strength automatically.
- Evaluates five password security rules.
- Assigns a score between 0 and 5.
- Identifies missing password requirements.
- Stores multiple user evaluations using structures and arrays.
- Displays a summary report.
- Prevents empty passwords and limits password input length.
- Uses manual character checking without the "ctype.h" library.

8. Conclusion

This project helps users understand password strength by checking different password requirements. It also demonstrates important C programming concepts such as structures, arrays, loops, conditional statements, and string handling.

Note: This is an educational project. It stores passwords as plain text and should not be used as a real password security system.

9.Author
Name:ANANTHOJU LIKISHA
Course: B.tech -Computer Science and Engineering
Language:C
