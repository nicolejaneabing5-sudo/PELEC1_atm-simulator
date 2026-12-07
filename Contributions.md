MEMBER CONTRIBUTIONS

![Groupmates](members/members.jpeg.jpeg)

1. Abing

- Created the GitHub repository and initialized the Django project and framework.
- Developed the card insertion and removal functionality using HTML, CSS, and JavaScript.
- Implemented account validation and improved transaction validation to ensure proper handling of user inputs.
- Fixed and enhanced deposit, withdrawal, and new transaction functionalities, resolving errors in the system.
- Improved the ATM dashboard by adding quick amount buttons and a menu drawer with Account Information, Withdrawal Limits, Change PIN, Help, and Logout.
- Developed the Change PIN feature, established system notifications, and refined related business logic in `domain.py` and other files.
- Conducted system testing, debugging, frontend-backend integration, and assisted with the final system preparation and deployment.

2. Beran

- Implemented input validation logic within the classes to reject zero or negative amounts, non-numeric inputs, and overdrafts without modifying account balances when transactions fail.
- Created the `ATMService` class to manage active accounts and handle session states.
- Added sample accounts and transactions, along with unit tests covering standard transaction flows and edge cases, including overdrafts, transaction limits, and minimum balance requirements.
- Developed Django views to instantiate predefined accounts with starting balances through `ATMService`.
- Strengthened backend validation to detect invalid amounts, non-numeric inputs, and transaction limit violations while providing appropriate error messages.
- Implemented Django view endpoints to handle frontend deposit and withdrawal requests through `ATMService`.
- Updated deposit and withdrawal logic to accommodate minimum and maximum transaction requirements.
- Conducted various backend tests to verify transaction processing, validation, and system behavior.

3. Cardona

- Implemented the base `Account` class with its corresponding attributes and developed the `Transaction` class to represent transaction details.
- Developed the `SavingsAccount` and `CheckingAccount` classes, including overridden withdrawal methods with account-specific withdrawal conditions.
- Managed temporary transaction history lists in memory and implemented deposit and withdrawal processing.
- Passed account and transaction data to Django templates and reviewed the related code.
- Ensured that `Transaction` objects are properly appended to the active session history and cleared when the session is locked.
- Updated and refined deposit and withdrawal logic, including minimum and maximum transaction requirements.
- Reviewed and tested the account and transaction functionalities to ensure proper integration with the ATM service and accurate transaction processing.

4. Dablo

- Developed the HTML and CSS templates for the All Transactions History modal (View All popup screen).
- Started drafting modal templates for transaction success notifications.
- Added popup interfaces for balance inquiries, displaying the total Savings and Checking account balances.
- Implemented transaction history displays arranged from newest to oldest.
- Developed receipt history displays for completed transactions and when previously recorded transactions are viewed.
- Reviewed and checked the codes to identify possible errors, inconsistencies, and issues that needed correction.
- Monitored and documented code changes, updates, and individual member contributions.

5. Illustrisimo

- Created the initial system prototype.
- Developed the HTML layout and CSS styling for the PIN Login Screen.
- Added JavaScript functionality to handle PIN keypad button interactions and finalized the CSS and JavaScript for PIN entry.
- Developed the Main Dashboard using HTML, CSS, and JavaScript, including Savings and Checking account cards, transaction logs with account-switching functionality, and a new transaction panel with quick amount buttons.
- Implemented the Lock Session button to clear session data and safely redirect users to the PIN Login Screen.
- Integrated the OOP folder and utilized the existing logic to run the frontend functionality with JavaScript.
- Updated system logic and related files, conducted testing to identify and resolve errors.
-Transferred the test account implementation to `test.py`.


OOP Implementation Summary — ABC Bank ATM Simulator

1. Encapsulation & Controlled Access
- File & Class:
 `atm/oop/domain.py` (`Account`) and `atm/oop/atm_service.py` (`ATMService`)
- Key Members: 
`_balance`, `_daily_withdraw`, `_daily_date`, `balance` (`@property`), `check_balance()`, `withdrawn_today` (`@property`), `__accounts`, `__pin`, `__session_active`, `__failed_attempts`, `__max_attempts`, `session_active` (`@property`).

- Implementation: Account balances and daily withdrawal totals are stored as protected attributes (`_balance`, `_daily_withdraw`) and read via `@property` / `check_balance()` / `withdrawn_today`, while `ATMService` encapsulates session and PIN attempt state behind private attributes (`__`) and controlled methods/properties.

2. Inheritance
- File & Classes:
`atm/oop/domain.py` (`Account` as base class; `SavingsAccount` and `CheckingAccount` as subclasses)
- Key Members:
 `Account.__init__()`, `SavingsAccount.__init__()`, `CheckingAccount.__init__()` calling `super().__init__(...)`.

- Implementation:`SavingsAccount` and `CheckingAccount` inherit shared attributes and behaviors from `Account` (`account_number`, `_balance`, `account_type`, `transaction_history`, `_roll_day()`, `validate_amount()`, and `deposit()`) while setting account-specific transaction and minimum-balance limits.

3. Polymorphism & Method Overriding
- Files, Classes & Methods: `atm/oop/domain.py` (`Account.withdraw()`, `SavingsAccount.withdraw()`, `CheckingAccount.withdraw()`) and `atm/views.py` (`transact()`)

- Implementation: `Account.withdraw()` defines the withdrawal interface (`NotImplementedError` if unimplemented in a subclass). `SavingsAccount.withdraw()` enforces a `₱10,000` per-transaction limit and `CheckingAccount.withdraw()` enforces a `₱25,000` per-transaction limit (both enforcing `₱50,000` daily limits and a `₱500` minimum remaining balance). In `views.py`, `transact()` invokes `acc.withdraw(amount)` uniformly regardless of account subtype.

4. Object Collaboration (`Transaction` & `Account`)
- Files, Classes & Methods: 
`atm/oop/domain.py` (`Transaction.__init__()`, `Account.deposit()`, `SavingsAccount.withdraw()`, `CheckingAccount.withdraw()`) and `atm/oop/sample_accounts.py` (`_log()`)

- Implementation: Successful `deposit()` and `withdraw()` calls instantiate a `Transaction` object (`timestamp`, `type`, `amount`, `reference_number`) and append it to `account.transaction_history`, which `sample_accounts._log()` formats into session history rows.

5. Exception Handling & Input Validation
- Files, Classes & Methods:
 `atm/oop/domain.py` (`ATMError`, `Account.validate_amount()`, `SavingsAccount.withdraw()`, `CheckingAccount.withdraw()`), `atm/oop/atm_service.py` (`ATMService.authenticate()`), and `atm/views.py` (`transact()`)

- Implementation: `validate_amount()` validates numeric/finite values, positive amounts, whole pesos, `₱100` bill steps, and minimum amounts, raising `ATMError` on invalid input or violated account rules. `transact()` catches `ATMError`, logs the failure to `ActivityLog`, and returns an error response while leaving account balances unchanged.
