# Password-Strength-Analyzer

## Overview

Password Strength Analyzer is a simple tool that evaluates the strength of user-entered passwords. It helps users create secure passwords by checking various security criteria and providing suggestions for improvement.

## Features

* Checks password length
* Verifies the presence of uppercase letters
* Verifies the presence of lowercase letters
* Checks for numbers and special characters
* Calculates password strength (Weak, Medium, Strong)
* Provides suggestions to improve password security

## Technologies Used

* Python
* Regular Expressions (Regex)

## How It Works

The program analyzes a password based on:

1. Length of the password
2. Use of uppercase and lowercase letters
3. Inclusion of numbers
4. Inclusion of special characters

Based on these factors, the password is categorized as:

* Weak
* Medium
* Strong

## Installation

1. Clone the repository:

```bash
git clone https://github.com/BattulaUdayasri/Password-Strength-Analyzer.git
```

2. Navigate to the project folder:

```bash
cd Password-Strength-Analyzer
```

3. Run the program:

```bash
python password_strength_analyzer.py
```

## Example

Input:

```text
Enter Password: Password@123
```

Output:

```text
Password Strength: Strong
```

## Learning Outcomes

* Understanding password security principles
* Working with Python string handling
* Using Regular Expressions (Regex)
* Building basic cybersecurity tools

## Future Enhancements

* Password breach detection
* Password history tracking
* GUI-based interface
* Database integration to prevent password reuse

## Author

**Battula Udaya Sri**

## License

This project is open-source and available under the MIT License.