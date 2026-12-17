# Bank System OOP

A C++ console app for managing bank clients, accounts, and system users. It stores records in local text files rather than a database.

- **Clients and transactions:** List, add, update, delete, and find clients. Deposit, withdraw, transfer between accounts, view total balances, and read the transfer log.
- **Users and login:** Sign in with a username and password, manage system users and their permissions, and view the login register.
- **Currencies:** List and find currencies, update local exchange rates, and calculate conversions through USD using the stored rates.

## How it runs

### Build and run on Windows

1. In Visual Studio, create an empty C++ project. Add `Main.cpp` as the source file and keep the `.h` files beside it. The repo does not include a Visual Studio solution or project file.
2. Set the project's **Debugging > Working Directory** to the folder containing the `.txt` data files. The app opens them by relative path and needs write access to save changes and append log entries.
3. Build and run. The first screen asks for a username and password from `Users.txt`.

Use the MSVC toolset: the code uses Microsoft-style `__declspec(property(...))` declarations and Windows console commands such as `cls` and `pause`.

### Session flow

- A successful sign-in is recorded in `LoginRegister.txt` before the main menu opens.
- Three failed attempts end the program.
- **Logout** clears `CurrentUser` and returns to the login screen. It does not close the app.

## Source files

### Entry point, models, and helpers

| File | What it contains |
| --- | --- |
| `Main.cpp` | Entry point and login loop. |
| `Global.h` | Defines the global `CurrentUser` object. |
| `clsPerson.h` | Base class for first name, last name, email, phone, and full name. |
| `clsBankClient.h` | Client records, account balance operations, and transfer logging. |
| `clsUser.h` | User records, credential lookup, permission checks, and login logging. |
| `clsCurrency.h` | Currency records, lookup by code or country, rate updates, and conversion. |
| `clsScreen.h` | Shared screen header and access check. |
| `clsDate.h` | Calendar and date helpers, including timestamps for the logs. |
| `clsString.h` | String helpers, including splitting text records. |
| `clsUtil.h` | General helpers, including the password transform and number-to-text conversion. |
| `clsInputValidate.h` | Console input helpers for strings, numbers, ranges, and date validation. |

### Screens

| Area | File | What it contains |
| --- | --- | --- |
| Session | `clsLoginScreen.h` | Credential prompt and retry limit. |
| Session | `clsMainScreen.h` | Main menu routing and logout. |
| Session | `clsLoginRegisterScreen.h` | Login register display. |
| Clients | `clsClientListScreen.h` | Client list. |
| Clients | `clsAddNewClientScreen.h` | New client form. |
| Clients | `clsDeleteClientScreen.h` | Client lookup and deletion confirmation. |
| Clients | `clsUpdateClientScreen.h` | Client lookup and editing form. |
| Clients | `clsFindClientScreen.h` | Client lookup by account number. |
| Transactions | `clsTransactionsScreen.h` | Transactions menu. |
| Transactions | `clsDepositScreen.h` | Deposit into a client account. |
| Transactions | `clsWithdrawScreen.h` | Withdraw from a client account. |
| Transactions | `clsTotalBalancesScreen.h` | Account balances and their sum. |
| Transactions | `clsTransferScreen.h` | Transfer between client accounts. |
| Transactions | `clsTransferLogScreen.h` | Transfer history display. |
| Users | `clsManageUsersScreen.h` | Manage Users menu. |
| Users | `clsListUsersScreen.h` | User list. |
| Users | `clsAddNewUserScreen.h` | New user form and permission selection. |
| Users | `clsDeleteUserScreen.h` | User lookup and deletion confirmation. |
| Users | `clsUpdateUserScreen.h` | User editing and permission selection. |
| Users | `clsFindUserScreen.h` | User lookup by username. |
| Currency | `clsCurrencyExchangeMainScreen.h` | Currency Exchange menu. |
| Currency | `clsCurrenciesListScreen.h` | Currency list. |
| Currency | `clsFindCurrencyScreen.h` | Currency lookup by code or country. |
| Currency | `clsUpdateCurrencyRateScreen.h` | Exchange rate editing. |
| Currency | `clsCurrencyCalculatorScreen.h` | Conversion between two currencies. |

## Class structure

- `clsBankClient` and `clsUser` inherit **publicly** from `clsPerson`.
- All 25 concrete screens inherit **directly and with protected access** from `clsScreen`. Menu classes call other screens' static methods; they do not contain screen objects.
- `clsBankClient` defines the nested `stTrnsferLogRecord` struct. `clsUser` defines `stLoginRegisterRecord` and the `enPermissions` enum. `CurrentUser` is a global `clsUser` object in `Global.h`, not a member of `clsScreen`.

Hollow arrowheads point to base classes. Dashed arrows show selected dependencies and identify the nested record types.

### Models and shared code

```mermaid
---
config:
  look: classic
  theme: neutral
  class:
    hideEmptyMembersBox: true
---
classDiagram
    direction LR

    clsPerson <|-- clsBankClient
    clsPerson <|-- clsUser
    clsBankClient ..> stTrnsferLogRecord : nested record
    clsUser ..> stLoginRegisterRecord : nested record
    clsBankClient ..> clsDate : transfer timestamps
    clsUser ..> clsUtil : password transform
    clsCurrency ..> clsString : record parsing
    clsInputValidate ..> clsDate : date validation
    clsScreen ..> clsUser : checks permissions

    classDef base fill:#dbece6,stroke:#548777,color:#251f21
    cssClass "clsPerson" base
```

### Screen inheritance

```mermaid
---
config:
  look: classic
  theme: neutral
  class:
    hideEmptyMembersBox: true
---
classDiagram
    direction LR

    clsLoginScreen --|> clsScreen
    clsMainScreen --|> clsScreen
    clsLoginRegisterScreen --|> clsScreen
    clsClientListScreen --|> clsScreen
    clsAddNewClientScreen --|> clsScreen
    clsDeleteClientScreen --|> clsScreen
    clsUpdateClientScreen --|> clsScreen
    clsFindClientScreen --|> clsScreen
    clsTransactionsScreen --|> clsScreen
    clsDepositScreen --|> clsScreen
    clsWithdrawScreen --|> clsScreen
    clsTotalBalancesScreen --|> clsScreen
    clsTransferScreen --|> clsScreen
    clsTransferLogScreen --|> clsScreen
    clsScreen <|-- clsManageUsersScreen
    clsScreen <|-- clsListUsersScreen
    clsScreen <|-- clsAddNewUserScreen
    clsScreen <|-- clsDeleteUserScreen
    clsScreen <|-- clsUpdateUserScreen
    clsScreen <|-- clsFindUserScreen
    clsScreen <|-- clsCurrencyExchangeMainScreen
    clsScreen <|-- clsCurrenciesListScreen
    clsScreen <|-- clsFindCurrencyScreen
    clsScreen <|-- clsUpdateCurrencyRateScreen
    clsScreen <|-- clsCurrencyCalculatorScreen

    classDef base fill:#dbece6,stroke:#548777,color:#251f21
    cssClass "clsScreen" base
```

### Screen hierarchy at a glance

The tree groups the direct children of `clsScreen` by area. The group labels are not classes.

```text
clsScreen
├── Session:      clsLoginScreen, clsMainScreen, clsLoginRegisterScreen
├── Clients:      clsClientListScreen, clsAddNewClientScreen,
│                 clsDeleteClientScreen, clsUpdateClientScreen, clsFindClientScreen
├── Transactions: clsTransactionsScreen, clsDepositScreen, clsWithdrawScreen,
│                 clsTotalBalancesScreen, clsTransferScreen, clsTransferLogScreen
├── Users:        clsManageUsersScreen, clsListUsersScreen, clsAddNewUserScreen,
│                 clsDeleteUserScreen, clsUpdateUserScreen, clsFindUserScreen
└── Currency:     clsCurrencyExchangeMainScreen, clsCurrenciesListScreen,
                  clsFindCurrencyScreen, clsUpdateCurrencyRateScreen,
                  clsCurrencyCalculatorScreen
```

## Data files

The app reads and writes one record per line, with fields separated by `#//#`.

| File | Fields in storage order | Used by |
| --- | --- | --- |
| `Clients.txt` | First name, last name, email, phone, account number, PIN, balance | `clsBankClient` |
| `Users.txt` | First name, last name, email, phone, username, encoded password, permission mask | `clsUser` |
| `Currencies.txt` | Country, currency code, currency name, units per USD | `clsCurrency` |
| `LoginRegister.txt` | Date/time, username, encoded password, permission mask | `clsUser` |
| `TransfersLog.txt` | Date/time, source account, destination account, amount, source balance after, destination balance after, operator username | `clsBankClient` |

Client PINs are stored as text. Passwords are stored with a reversible transform, and the login register screen displays the decoded value. Use test data rather than real credentials.

## Permissions

`clsUser` stores permissions as a bitmask. Each selected permission adds its flag to the mask; `0` means no flags. `clsScreen::CheckAccessRights()` checks the signed-in user before opening a restricted screen or submenu.

| Value | Code flag | Grants access to |
| ---: | --- | --- |
| `-1` | `eAll` | All permission-gated operations |
| `1` | `pListClients` | Show Client List |
| `2` | `pAddNewClient` | Add New Client |
| `4` | `pDeleteClient` | Delete Client |
| `8` | `pUpdateClients` | Update Client Info |
| `16` | `pFindClient` | Find Client |
| `32` | `pTranactions` | Transactions submenu |
| `64` | `pManageUsers` | Manage Users submenu |
| `128` | `pShowLogInRegister` | Login Register |

Currency Exchange is available after sign-in and has no separate permission flag or access check.

## Menus

### Main menu

| Key | Option |
| ---: | --- |
| 1 | Show Client List |
| 2 | Add New Client |
| 3 | Delete Client |
| 4 | Update Client Info |
| 5 | Find Client |
| 6 | Transactions |
| 7 | Manage Users |
| 8 | Login Register |
| 9 | Currency Exchange |
| 10 | Logout |

### Submenus

| Key | Transactions | Manage Users | Currency Exchange |
| ---: | --- | --- | --- |
| 1 | Deposit | List Users | List Currencies |
| 2 | Withdraw | Add New User | Find Currency |
| 3 | Total Balances | Delete User | Update Rate |
| 4 | Transfer | Update User | Currency Calculator |
| 5 | Transfer Log | Find User | Back to Main Menu |
| 6 | Back to Main Menu | Back to Main Menu | Not available |
