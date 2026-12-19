# ATM-Management-System
A simple ATM Management System developed using Python. It allows users to check account balance, deposit money, and withdraw money through a menu-driven interface.

# ATM MANAGEMENT SYSTEM

balance = 5000

while True:
    print("\n===== ATM MANAGEMENT SYSTEM =====")
    print("1. Check Balance")
    print("2. Deposit Money")
    print("3. Withdraw Money")
    print("4. Exit")

    choice = input("Enter your choice: ")

    if choice == "1":
        print("Your Balance is:", balance)

    elif choice == "2":
        amount = float(input("Enter deposit amount: "))

        if amount > 0:
            balance += amount
            print("Money Deposited Successfully!")
            print("Current Balance:", balance)
        else:
            print("Enter a valid amount")

    elif choice == "3":
        amount = float(input("Enter withdrawal amount: "))

        if amount <= 0:
            print("Enter a valid amount")
        elif amount <= balance:
            balance -= amount
            print("Please collect your money")
            print("Remaining Balance:", balance)
        else:
            print("Insufficient Balance")

    elif choice == "4":
        print("Thank You for Using ATM!")
        break

    else:
        print("Invalid Choice!")
