Title
ATM Simulator

Members
Group 4

Abing, Nicole Jane P.
Beran, Jane Rose
Cardona, Angel Trisha
Dablo, Lorine 
Illustrisimo, Charmaine

Python ver
Python 3.14

Setup commands
(ex. Step by step command to setup the environment, install requirements etc.)

Run instructions
(Exact steps/commands to start the Django development server (python manage.py runserver) and open the app )

Main workflow


Login flow
1. GET / runs pin_entry , which renders pin_entry.html with attempts and lock
state.
2. card_insert.js hides the keypad until the card is inserted.
3. The user types a PIN and pin.js posts it to /verify-pin/ .
4. verify_pin calls pin_store.check() , updates the session, logs to ActivityLog ,
and returns JSON.
5. On success, the browser redirects to /dashboard/ .

Transaction flow
1. The user selects an account card, a type, and an amount, then submits.
2. dashboard.js posts to /dashboard/transaction/ with the CSRF header.
3. transact checks login and input, calls validate_amount , then deposit() or
withdraw() on the account object.
4. The view logs the result, adds the history row, and returns JSON with new balances
and pre-rendered rows.
5. applyState() updates everything and opens the receipt.

Lock flow
1. The user clicks "Lock session" or menu Logout.
2. card_insert.js intercepts, plays the eject animation, then navigates to /lock/ .
3. lock_session logs the event, flushes the session, and redirects to the PIN page.

Known limitation
All account holders, card numbers, balances, and transactions are fictional for educational simulation. 
Users cannot create new fictional accounts dynamically in the UI or transfer funds directly between Checking and Savings accounts; only deposits and withdrawals on the two predefined accounts are supported. 
Sample account balances and the session history list are initialized in memory on server startup (sample_accounts.py) and reset when the server restarts or reloads.
The project is created for educational/local simulation rather than production banking 
