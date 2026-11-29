# Group-Expense-Tracker
A program that allows users to keep track of expenses and splits while traveling with a group.

## The Problem

The problem I want to solve is managing and splitting expenses when traveling as a group. Often times it is hard to keep track of who paid for what while on a trip with many people, which can lead to overspending beyond your set budget.

## How it Works

The program is a Java command line program where users can create a trip or access a current existing one. If no trip exists, users will have the ability to create one, add trip details, set group and personal budgets, to create the the trip. They from the tracker menu, they will have the option to add expenses and specify among whom the expenses were shared, make payments and settle balances, as well as the ability to view current balances and budgets. Furthermore, users will have the option to save the trip so that they can quit the program and come back later while having their data and records preserved. Finally, the users may also chose to end the trip where they are given a detailed final summary and any leftover balances from the trip and the old trip data is deleted. 

![System Design Diagram](System-Design.png)


## Tech Stack

- **Language:**  Java
- **Libraries:** Java's Library: IO, Util, Serializable, and LocalDate
- **External tools:** N/A


## Setup

```
Before Setup:
  Ensure the Java version installed is JDK 25 or higher.
  Check version by running: java -version
  Download the latest Java Version here: https://www.oracle.com/java/technologies/downloads/

    
The Setup:

1) To setup the program, first clone the project:
    * git clone https://github.com/darsh05singh/Group-Expense-Tracker.git
2) Once cloned, open the project directory:
    * cd Group-Expense-Tracker
3) The next step is to compile the java file by running the following command in the terminal:
    * javac -d out src/*.java
4) Finally, run the program by entering the following command:
    * java -cp out Main

To Keep in Mind:
   * Ensure that you are always running the program from the project directory


```

## Usage

**How the program runs**

Add Expense Example for a new trip:

```
Welcome to the Group Expense Tracker

Enter the trip name: Hawaii Trip
Please enter the number of members in the trip: 4

Please enter member 1 name: Alex
Please enter the personal budget for Alex: $500
Please enter member 2 name: John
Please enter the personal budget for John: $700
Please enter member 3 name: Max
Please enter the personal budget for Max: $750
Please enter member 4 name: Steve
Please enter the personal budget for Steve: $675

Please enter the group budget for the trip: $1500

Please select one of the following options:
 1) Add Expense
 2) Add Payment
 3) View Balance Summary
 4) View Group Budget
 5) View Personal Budgets
 6) Save and Exit
 7) End Trip
Enter the integer next to your selection: 1

Enter the expense amount: $100

Below are the trip members
Name: Alex ID: 1
Name: John ID: 2
Name: Max ID: 3
Name: Steve ID: 4

Among how many members was the expense split (including the payer): 2

Enter the ID for each member involved in the split (including the payer): 
Enter ID #1 : 3
Enter ID #2 : 4

Enter the ID for the payer: 4

Please enter the date of the expense in the following format YYYY-MM-DD
Enter the date: 2025-10-12


EXPENSE SUCCESSFULLY ADDED
--------------------------
The current balances are:
Max owes Steve $50.00


GROUP BUDGET UPDATE: 
--------------------
The remaining group budget is $1400.00


PERSONAL BUDGET UPDATE
----------------------
The remaining personal budget for Alex is $500.00
The remaining personal budget for Steve is $625.00
The remaining personal budget for Max is $700.00
The remaining personal budget for John is $700.00
```

Add Payment Example for an existing trip:

```
Welcome Back to the Group Expense Tracker
Here is the current balance summary for the trip: Hawaii Trip


The current balances are:
Max owes Steve $50.00


GROUP BUDGET UPDATE: 
--------------------
The remaining group budget is $1400.00



PERSONAL BUDGET UPDATE
----------------------
The remaining personal budget for Alex is $500.00
The remaining personal budget for Steve is $625.00
The remaining personal budget for Max is $700.00
The remaining personal budget for John is $700.00


Please select one of the following options:
 1) Add Expense
 2) Add Payment
 3) View Balance Summary
 4) View Group Budget
 5) View Personal Budgets
 6) Save and Exit
 7) End Trip
Enter the integer next to your selection: 2

Below are the trip members
Name: Alex ID: 1
Name: John ID: 2
Name: Max ID: 3
Name: Steve ID: 4

Enter below the IDs for the payer and the receiver
Payer ID: 3
Receiver ID: 4

Enter the payment amount: $25

Please enter the date of the payment in the following format YYYY-MM-DD
Enter the date: 2025-10-19


PAYMENT SUCCESSFULLY ADDED
--------------------------
The current balances are:
Max owes Steve $25.00


```



## Roadmap

- [X] Expense and payment tracking 
- [X] Allowing users to save their trip data
- [X] Group and personal budget tracking update
- [ ] The ability to add custom splits
- [ ] Be able to work with and store multiple trips at once 

## Author

Darsh Singh

- Project Demo Video: https://youtu.be/c3oZM67beHA
- GitHub: https://github.com/darsh05singh


