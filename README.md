Simple Python Banking System
This is a basic, command-line banking application written in Python. It demonstrates the use of classes and a simple dictionary as an in-memory database to manage user accounts, deposits, and withdrawals.

Features
User Authentication: A basic login system that checks a user's name and account number against a hardcoded database.

Admin Access: A separate login and welcome message for a special "Admin" user.

Account Operations:

Check Balance: View the current account balance.

Deposit: Add funds to the account.

Debit (Withdraw): Remove funds from the account.

Error Handling:

Prevents users from withdrawing more money than they have.

Catches invalid (non-numeric) inputs for transaction amounts.

Displays "User Not Found" or "Access Denied" for incorrect login credentials.

How It Works
1. In-Memory Database

The application uses a Python dictionary named database to store all user information.

Python
database = {
    1: ["Arihant", "123", 34000],
    2: ["Sharaj", "345", 98000],
    3: ["Namay", "789", 45000],
    4: ["Nidhi", "32", 0],
    5: ["Admin", "admin@123"]
}
User accounts follow the format: id: [Name, AccountNumber, Balance]

The Admin account has a different structure: id: [Name, Password]

Note: Because this database is in-memory, all changes will be lost every time the script is stopped and restarted.

2. The Bank Class

A single Bank class handles all the logic.

__init__(self, name, account): This method is intended to initialize the object. (Note: The current implementation re-prompts the user for input instead of using the passed-in variables. See "Improvements" section).

admin_access(self): Checks if the logged-in user is the "Admin" and prints a welcome message.

account_balance(self): The main menu for regular users. It validates the user, displays their balance, and presents the deposit/debit menu.

deposit(self, value): Prompts the user for a deposit amount and adds it to their balance.

debit(self, value): Prompts the user for a withdrawal amount. It checks for sufficient funds before updating the balance.

How to Run
Make sure you have Python 3 installed.

Save the code as a Python file (e.g., bank.py).

Open your terminal or command prompt.

Navigate to the directory where you saved the file.

Run the script using the following command:

Bash
python bank.py
Follow the on-screen prompts to log in and perform transactions.
