
# Student Grade Management System

## 1. Project Introduction

A student grade management system developed with Python.
This project is designed to practice Python programming,
modular programming, and Git version control.

## 2. Features

- 0 -- Check the student list
- 1 -- Add student information
- 2 -- Change student grades
- 3 -- Delete student information
- 4 -- Calculate the average score
- 5 -- Find the highest and lowest scores
- 6 -- Sort by grades in descending order
- -1 -- Exit the program

## 3. Input Rules and Restrictions

### In adding and modifying programs
- The name can only be letters.
- The input range for scores is: 0–100.
- Type 'esc' to cancel.
### Other things to note
- The data currently doesn't support persistence.

## 4. Project Structure

```text
Student-Grade-Management/
├── README.md
├── .gitignore
├── grade_main.py
└── grade_tools.py
```

- `grade_main.py`: Main program entry point.
- `grade_tools.py`: Contains core functions.
- `README.md`: Project documentation.

## 5. Requirements

- Test environment: Python 3.12.8

## 6. How to Run

Run the following command:

```bash
python grade_main.py
```