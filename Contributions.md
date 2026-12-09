MEMBER CONTRIBUTIONS

![Groupmates](members/members.jpeg.jpeg)

MEMBER CONTRIBUTIONS

1. Abing

- Established the project's GitHub repository, initialized the Django framework, and structured the initial application architecture.
- Designed and implemented the ATM card insertion and removal functionality using HTML, CSS, and JavaScript.
- Implemented account validation and strengthened transaction validation to ensure accurate input handling and prevent invalid transactions.
- Developed, debugged, and enhanced core ATM operations, including deposits, withdrawals, and transaction processing.
- Improved the ATM dashboard by integrating quick amount selection buttons and a navigation drawer featuring Account Information, Withdrawal Limits, Change PIN, Help, and Logout.
- Developed the Change PIN functionality, implemented system notifications, and enhanced the supporting business logic in `domain.py` and other application components.
- Conducted system testing, troubleshooting, and frontend-backend integration while contributing to final system refinement and deployment preparation.

2. Beran

- Implemented transaction validation within the account classes to prevent invalid operations, including zero or negative amounts, non-numeric inputs, and overdrafts, while ensuring account balances remain unchanged when transactions fail.
- Designed and developed the `ATMService` class to manage active accounts, coordinate ATM operations, and handle user session states.
- Prepared sample account records and transaction data to support system demonstration and testing.
- Developed unit tests covering standard transaction operations and various edge cases, including overdrafts, transaction limits, and minimum balance requirements.
- Integrated the backend account management system with Django by developing views that initialize predefined accounts and starting balances through `ATMService`.
- Implemented Django view endpoints to process frontend deposit and withdrawal requests and connect user interactions with the backend transaction logic.
- Enhanced backend validation to detect invalid transaction amounts, non-numeric inputs, and transaction limit violations while providing appropriate error messages.
- Refined deposit and withdrawal processing to enforce minimum and maximum transaction requirements.
- Performed backend testing to verify transaction accuracy, validation rules, account balance updates, and overall system behavior.

3. Cardona

- Designed and implemented the foundational `Account` class, defining the essential account attributes and methods required for account management.
- Developed the `Transaction` class to organize and represent transaction information, including relevant transaction details.
- Created the `SavingsAccount` and `CheckingAccount` subclasses using object-oriented inheritance and method overriding to implement account-specific withdrawal conditions.
- Implemented deposit and withdrawal processing and managed temporary transaction history records in memory.
- Integrated account and transaction information with Django templates to make backend data accessible to the frontend.
- Implemented session-based transaction history management, ensuring that `Transaction` objects are properly recorded in the active session and cleared when the session is locked.
- Refined deposit and withdrawal operations to support minimum and maximum transaction requirements and maintain consistency across account types.
- Reviewed and tested account management and transaction processing functionalities to ensure compatibility with `ATMService` and proper integration with the overall system.

4. Dablo

- Designed and developed the HTML and CSS templates for the All Transactions History modal, providing users with an interface to view their complete transaction records.
- Drafted modal layouts for transaction success notifications to provide clear feedback after completed operations.
- Developed popup interfaces for balance inquiries, displaying the available Savings and Checking account balances.
- Implemented transaction history displays with chronological ordering, presenting the most recent transactions first.
- Created receipt history interfaces for completed transactions, allowing users to review previously recorded transaction details.
- Reviewed frontend and backend code to identify potential errors, inconsistencies, and integration issues requiring correction.
- Monitored and documented project modifications, code updates, and individual member contributions to maintain organized project records.

5. Illustrisimo

- Developed the initial system prototype, establishing the foundation for the ATM simulator's user interface and overall layout.
- Designed and implemented the PIN Login Screen using HTML and CSS.
- Developed JavaScript functionality for PIN keypad interactions, enabling users to enter their PIN through on-screen buttons.
- Designed and developed the Main Dashboard using HTML, CSS, and JavaScript, incorporating Savings and Checking account cards, transaction logs with account-switching functionality, and a new transaction panel with quick amount buttons.
- Implemented the Lock Session functionality to clear session data and redirect users to the PIN Login Screen when ending an active session.
- Integrated the existing Object-Oriented Programming (OOP) components and utilized the implemented business logic to support frontend functionality through JavaScript.
- Updated system logic and related project files while conducting tests to identify and resolve functionality and interface issues.
- Organized and transferred the test account implementation into `test.py` to separate test account configurations from the main application code.
- Refined and tested the developed interface and its related functionalities to improve consistency and ensure proper operation within the system.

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
