# PELEC ATM Simulator

A Django-based ATM Simulator application.

ABC Bank ATM Simulator is a Django-based web application that simulates an ATM session with card insertion/ejection, PIN authentication, Checking and Savings accounts with distinct withdrawal rules, deposits, withdrawals, receipts, session transaction history, and activity logging.

## Group 4 Members
- Abing, Nicole Jane P.
- Beran, Jane Rose
- Cardona, Angel Trisha
- Dablo, Lorine 
- Illustrisimo, Charmaine

## Environment & Requirements
- **Python:** Python 3.14
- **Framework:** Django 6.1.3

## Setup Commands and Run Instructions

--Follow these exact steps from top to bottom to get the project working on your local machine.---

1. Download and Clone the Repository
Open your Terminal (Mac) or Command Propmt / Powershell (Windows) and run: 

```bash
git clone [https://github.com/nicolejaneabing5-sudo/PELEC1_atm-simulator.git](https://github.com/nicolejaneabing5-sudo/PELEC1_atm-simulator.git)
cd PELEC1_atm-simulator
```

2. Set Up Your Virtual Environment (venv)

#### On Windows:

```bash
python -m venv venv
venv\Scripts\activate
```
#### On Mac / Linux:

```bash
python3 -m venv venv
source venv/bin/activate
```

3. Install Django & Dependencies
Make sure your virtual environment (venv) is active, then run:

```bash
pip install django
```

4. Initialize the Database (not necessary)
Run the initial migrations to set up your local database:

```bash
python manage.py makemigrations
python manage.py migrate
```

5. Start the Development Server

```bash
python manage.py runserver
```

--Open your browser and visit:` http://127.0.0.1:8000/` to confirm if works!

### --Daily Git Workflow for Team Members---

Team Workflow: Feature Branches

To keep our codebase clean and prevent conflicts, never push directly to dev or main, same ka sir Raph nga gitudlo. Every team member must work on their own assigned feature branch.

Step 1: Switch to dev and Get Latest Updates
-Before Starting any new work, switch to the dev branch and pull the latest changes.

```bash
git checkout dev
git pull origin dev
```

Step 2: Create Your own Feature Branch
-Create and switch to a new branch names after your assigned feature or task:

```bash
git checkout -b feature-your-task-name

example:
git checkout -b feature-html-desgin
git checkout -b feature-login-page
git checkout -b feature-deposit-view
```

Step 3: Write Code and Commit Changes
-Do your assigned work in VS Code, then stage and commit your changes with a clear message:

```bash
git add .
git commit -m "Add HTML Layout for ATM dashboard"
```

Step 4: Push Your Feature Branch to Github
-Push your local feature  branch up  to Github:

```bash
git push -u origin feature-your-task-name
```

Step 5: Open a Pull Request (PR)
Go to the repository page on GitHub: `https://github.com/nicolejaneabing5-sudo/PELEC1_atm-simulator`

Click the Compare & pull request banner that appears.

Set the base branch to dev and the compare branch to feature-your-task-name (dev ← feature-your-task-name).

Add a short title and description of your changes, then click Create pull request.

Notify the project leader to review and merge your Pull Request into dev..

## Main Workflow

### Login Flow
1. `GET /` runs `pin_entry` , which renders `pin_entry.html` with attempts and lock
state.
2. `card_insert.js` hides the keypad until the card is inserted.
3. The user types a PIN and `pin.js` posts it to `/verify-pin/`.
4. `verify_pin` calls `pin_store.check()` , updates the session, logs to `ActivityLog` ,
and returns JSON.
5. On success, the browser redirects to `/dashboard/`.

### Transaction flow
1. The user selects an account card (`Checking Account` or `Savings Account`), a type `Deposit` or `Withdrawal`, and an amount, then submits.
2. `dashboard.js` posts to `/dashboard/transaction/` with the CSRF header.
3. transact checks login and input, calls `validate_amount` , then `deposit()` or
`withdraw()` on the account object.
4. The view logs the result, adds the history row, and returns JSON with new balances
and pre-rendered rows.
5. `applyState()` updates everything and opens the receipt.

### Lock flow
1. The user clicks "Lock session" or menu Logout.
2. `card_insert.js` intercepts, plays the eject animation, then navigates to `/lock/`.
3. `lock_session` logs the event, flushes the session, and redirects to the PIN page.

## Known Limitations
- All account holders, card numbers, balances, and transactions are fictional for educational simulation. 
- Users cannot create new fictional accounts dynamically in the UI or transfer funds directly between Checking and Savings accounts; only deposits and withdrawals on the two predefined accounts are supported. 
- Sample account balances and the session history list are initialized in memory on server startup (sample_accounts.py) and reset when the server restarts or reloads.
- The project is created for educational/local simulation rather than production banking 
