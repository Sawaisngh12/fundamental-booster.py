Interactive Personal Data Collector 📝
📌 Project Description

The Interactive Personal Data Collector is a simple Python program that collects personal information from users through the command line.

It asks the user to enter their name, age, height, and favourite number. After collecting the information, it displays the entered data along with its data type and memory address. It also calculates the approximate birth year based on the user's age.

✨ Features
Collects user's name.
Collects user's age.
Collects user's height in meters.
Collects user's favourite number.
Displays the data type of each variable.
Displays the memory address of each variable using id().
Calculates the approximate birth year using the datetime module.
Interactive and beginner-friendly program.
🛠️ Technologies Used
Programming Language: Python
Module: datetime
Functions: input(), print(), type(), id()
Data Types: String, Integer, Float
📂 Project Structure
text
Interactive-Personal-Data-Collector/
│
├── personal_data_collector.py
└── README.md

▶️ How to Run the Project
Install Python on your computer.
Download or clone this repository.
Open the project folder in VS Code or any Python IDE.
Run the following command:
bash
python personal_data_collector.py

Enter your personal information when prompted.
View the collected information in the terminal.
💻 Sample Output
text
Welcome to the Interactive Personal Data Collector!

Please enter your name: Rahul
Please enter your age: 18
Please enter your height in meters: 1.75
Please enter your favourite number: 7

Thanks you! Here is the information we collected:

Name:Rahul,Type:<class 'str'>Memory address:...
Age: 18,Type:<class 'int'>Memory address:...
Height: 1.75,Type:<class 'float'>Memory address:...
Favourite Number: 7,Type:<class 'int'>Memory address:...

Your birth year is approximately: 2008 (based on your age of 18)

Thank you for using the Personal Data Collector. Goodbye!


Note: Memory addresses may differ each time the program runs. The birth year is approximate.

🎯 Learning Objectives

This project helps beginners understand:

Python variables and data types.
Taking user input.
Type conversion using int() and float().
Using type() to identify data types.
Using id() to get object identity.
Importing and using Python modules.
Working with the datetime module.
Using f-strings for formatted output.
🚀 Future Improvements
Add input validation.
Handle invalid user inputs using try-except.
Calculate birth year more accurately using birth date.
Store collected information in a file.
👨‍💻 Author

Created# fundamental-booster.py
