Contact Book – Python Project

This project is a command-line Contact Book system built using Python.
It supports adding, viewing, updating, searching, deleting, exporting, and importing contacts using CSV and JSON files.
It also logs every error into an error_log.txt file.

 Files Used
File	Purpose
contacts.csv	Stores contacts in table format (name, phone, email)
contacts.json	Stores exported contacts in JSON format
error_log.txt	Stores error messages with timestamps
main.py	Contains the Contact Book program code
 Features
 Add Contact

Add a new contact with name, phone, and email

Automatically checks for duplicates

Validates phone numbers and email IDs

-View Contacts

Displays all contacts in a neat table

Automatically sorts them alphabetically

 -Search Contact

Search by name (partial match supported)

 -Update Contact

Modify phone or email of an existing contact

- Delete Contact

Delete any contact by name

- Export to JSON

Save all contacts to a JSON file

Also creates a timestamped backup

- Load from JSON

Import contacts from a JSON file

Choose merge or overwrite mode

- Automatic Error Logging

All errors (CSV/JSON/invalid input) are logged inside error_log.txt with timestamps.

= Requirements

Python 3.8+

No external libraries required

= How to Run
Step 1: Prepare your files

Make sure the following files are in the same folder as the script:

main.py
contacts.csv
contacts.json
error_log.txt


If they are missing, the program will create them automatically.

Step 2: Run the program

In terminal:

python main.py


In Google Colab:

Upload your files

Run the script in a single cell

The program will start in interactive mode

🗂 CSV Format

Your contacts.csv must follow this structure:

name,phone,email
Shail,9876543210,shail21@gmail.com
Gaurav,9123456780,gaurav31@yahoo.com
Sk Imam,9988776655,skimam.31@hotmail.com

= JSON Format

Your contacts.json should look like this:

[
    { "name": "Shail", "phone": "9876543210", "email": "shail21@gmail.com" },
    { "name": "Gaurav", "phone": "9123456780", "email": "gaurav31@yahoo.com" },
    { "name": "Sk Imam", "phone": "9988776655", "email": "skimam.31@hotmail.com" }
]

= Error Log Example
[2025-11-21T12:30:45] Operation: Add Contact | Error: Invalid email format

= Optional: Running in Google Colab

Upload your contacts.csv, contacts.json, and program file

Or let the program create default sample files

At exit, Colab will ask if you want to download updated files

= Author

Shelly Rawat
A simple Python project built for learning file handling, validation, JSON, and CSV operations.
