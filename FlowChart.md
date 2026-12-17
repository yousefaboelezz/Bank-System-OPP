# Bank System OOP: Program flow

## 1. Login and main menu

```mermaid
%%{init: {"theme":"base","fontFamily":"Arial, Noto Color Emoji, sans-serif","themeVariables":{"darkMode":true,"background":"#10141c","primaryColor":"#1e2938","primaryTextColor":"#f1f5fa","primaryBorderColor":"#8594a9","lineColor":"#a8b5c6","edgeLabelBackground":"#1b2431","fontFamily":"system-ui, sans-serif"},"themeCSS":"& { background-color: #10141c !important; border-radius: 12px; } .label, .edgeLabel, .cluster-label { font-family: Arial, Noto Color Emoji, sans-serif; }","flowchart":{"curve":"monotoneY","wrappingWidth":200,"diagramPadding":16,"nodeSpacing":22,"rankSpacing":30}}}%%
flowchart TD
    START(["▶️ Start program"])
    LOGIN("🔐 Login screen<br/>Reset failed attempts to 0")
    INPUT("⌨️ Enter username and password")
    VALID{"✅ Credentials<br/>match?"}
    FAIL("❌ Invalid login<br/>Count the failure and show attempts left")
    LIMIT{"⚠️ 3 failed<br/>attempts?"}
    LOCK(["🔒 Show lock message<br/>End program"])
    RECORD("📝 Set current user<br/>Record successful login")
    MAIN("📋 Main menu")
    CHOICE{"🔢 Which option?"}
    PERM{"🛡️ Permission for<br/>selected screen?"}
    DENIED("⛔ Access denied")
    CLIENTS("👥 Client screens<br/>1 · Show Client List<br/>2 · Add New Client<br/>3 · Delete Client<br/>4 · Update Client Info<br/>5 · Find Client")
    REGISTER("📒 8 · Login Register<br/>Show successful login records")
    SUB("🗂️ Submenus<br/>6 · Transactions (see §2)<br/>7 · Manage Users (see §3)<br/>9 · Currency Exchange (see §3)")
    BACK("↩️ Press any key<br/>Return to Main Menu")
    OUT("🚪 Logout<br/>Clear current user")

    START --> LOGIN --> INPUT --> VALID
    VALID -->|No| FAIL --> LIMIT
    LIMIT -->|No: retry| INPUT
    LIMIT -->|Yes| LOCK
    VALID -->|Yes| RECORD --> MAIN --> CHOICE
    CHOICE -->|1–5 or 8| PERM
    PERM -->|No| DENIED --> BACK
    PERM -->|Yes: 1–5| CLIENTS --> BACK
    PERM -->|Yes: 8| REGISTER --> BACK
    CHOICE -->|6, 7 or 9| SUB -->|On return| BACK
    BACK --> MAIN
    CHOICE -->|10| OUT --> LOGIN

    classDef decision fill:#26364a,stroke:#a8b6c9,color:#f1f5fa
    classDef error fill:#442735,stroke:#d698a9,color:#fff3f6
    classDef key fill:#183943,stroke:#7fcabc,color:#e8fff9
    class VALID,LIMIT,CHOICE,PERM decision
    class FAIL,LOCK,DENIED error
    class START,RECORD,MAIN,BACK key
```

Each client action checks its own permission at its screen's entry; Login Register does the same. Transactions and Manage Users check permission when you enter their menus. A user with full access passes every check; otherwise the required permission must be set. Currency Exchange has no separate permission check.

**Client screens:** List shows the saved clients. Add asks for an unused account number before saving. Find, Delete, and Update ask again if the account number doesn't exist. Delete and Update only make changes after confirmation.

## 2. Transactions

```mermaid
%%{init: {"theme":"base","fontFamily":"Arial, Noto Color Emoji, sans-serif","themeVariables":{"darkMode":true,"background":"#10141c","primaryColor":"#1e2938","primaryTextColor":"#f1f5fa","primaryBorderColor":"#8594a9","lineColor":"#a8b5c6","edgeLabelBackground":"#1b2431","fontFamily":"system-ui, sans-serif"},"themeCSS":"& { background-color: #10141c !important; border-radius: 12px; } .label, .edgeLabel, .cluster-label { font-family: Arial, Noto Color Emoji, sans-serif; }","flowchart":{"curve":"monotoneY","wrappingWidth":200,"diagramPadding":16,"nodeSpacing":22,"rankSpacing":30}}}%%
flowchart TD
    ENTER(["📋 Main Menu · 6"])
    PERM{"🛡️ Transactions<br/>permission?"}
    DENIED("⛔ Access denied")
    MENU("💳 Transactions menu")
    CHOICE{"🔢 Which option?"}
    ACCOUNT("💵 1 · Deposit / 2 · Withdraw<br/>Get existing account and amount")
    CONFIRM{"❔ Confirm<br/>transaction?"}
    CANCEL("❌ Cancel operation")
    KIND{"🔀 Withdrawal?"}
    DEPOSIT("➕ Deposit and show new balance")
    FUNDS{"💰 Enough balance?"}
    WITHDRAW("➖ Withdraw and show new balance")
    LOW("⛔ Insufficient balance")
    TOTAL("📊 3 · Total Balances<br/>Show balances and their sum<br/>📒 5 · Transfer Log<br/>Show recorded transfers")
    TRANSFER("🔁 4 · Transfer<br/>Get existing source and destination<br/>and read transfer amount")
    CHECK{"💰 Amount within<br/>source balance?"}
    RETRY("⌨️ Enter another amount")
    TRANSFEROK{"❔ Confirm<br/>transfer?"}
    MOVE("💸 Attempt transfer<br/>On success, move funds and log it")
    CARDS("🧾 Display both accounts")
    BACK("↩️ Press any key<br/>Return to Transactions")
    EXIT(["📋 Press any key<br/>Return to Main Menu"])

    ENTER --> PERM
    PERM -->|No| DENIED --> EXIT
    PERM -->|Yes| MENU --> CHOICE
    CHOICE -->|1 or 2| ACCOUNT --> CONFIRM
    CONFIRM -->|No| CANCEL --> BACK
    CONFIRM -->|Yes| KIND
    KIND -->|No: deposit| DEPOSIT --> BACK
    KIND -->|Yes| FUNDS
    FUNDS -->|Yes| WITHDRAW --> BACK
    FUNDS -->|No| LOW --> BACK
    CHOICE -->|3 or 5| TOTAL --> BACK
    CHOICE -->|4| TRANSFER --> CHECK
    CHECK -->|No| RETRY --> CHECK
    CHECK -->|Yes| TRANSFEROK
    TRANSFEROK -->|Yes| MOVE --> CARDS
    TRANSFEROK -->|No| CARDS
    CARDS --> BACK
    CHOICE -->|6| EXIT
    BACK --> PERM

    classDef decision fill:#26364a,stroke:#a8b6c9,color:#f1f5fa
    classDef error fill:#442735,stroke:#d698a9,color:#fff3f6
    classDef key fill:#183943,stroke:#7fcabc,color:#e8fff9
    class PERM,CHOICE,CONFIRM,KIND,FUNDS,CHECK,TRANSFEROK decision
    class DENIED,CANCEL,LOW error
    class ENTER,MENU,BACK,EXIT key
```

Deposit, Withdraw, and Transfer keep asking for an account number until it exists. On a confirmed transfer, the screen reports success or failure before showing the two account cards.

## 3. Manage Users and Currency Exchange

```mermaid
%%{init: {"theme":"base","fontFamily":"Arial, Noto Color Emoji, sans-serif","themeVariables":{"darkMode":true,"background":"#10141c","primaryColor":"#1e2938","primaryTextColor":"#f1f5fa","primaryBorderColor":"#8594a9","lineColor":"#a8b5c6","edgeLabelBackground":"#1b2431","fontFamily":"system-ui, sans-serif","clusterBkg":"#151c27","clusterBorder":"#4b5b71","titleColor":"#f1f5fa"},"themeCSS":"& { background-color: #10141c !important; border-radius: 12px; } .label, .edgeLabel, .cluster-label { font-family: Arial, Noto Color Emoji, sans-serif; } .cluster-label text { fill: #f1f5fa !important; }","flowchart":{"curve":"monotoneY","wrappingWidth":200,"diagramPadding":16,"nodeSpacing":20,"rankSpacing":26}}}%%
flowchart LR
    subgraph USERS["👤 Manage Users"]
        direction TD
        UIN(["📋 Main Menu · 7"])
        UP{"🛡️ Manage Users<br/>permission?"}
        UD("⛔ Access denied")
        UM("👤 Manage Users menu")
        UC{"🔢 Which option?"}
        UVIEW("📂 1 · List Users<br/>5 · Find User by username")
        UADD("➕ 2 · Add New User<br/>Choose an unused username<br/>Set details and permissions, then save")
        UEDIT("🛠️ 3 · Delete User / 4 · Update User<br/>Find an existing username")
        UCONF{"❔ Confirm<br/>change?"}
        UWRITE("💾 Delete user or<br/>edit and save user details")
        UBACK("↩️ Press any key<br/>Return to Manage Users")
        UEXIT(["📋 Press any key<br/>Return to Main Menu"])

        UIN --> UP
        UP -->|No| UD --> UEXIT
        UP -->|Yes| UM --> UC
        UC -->|1 or 5| UVIEW --> UBACK
        UC -->|2| UADD --> UBACK
        UC -->|3 or 4| UEDIT --> UCONF
        UCONF -->|Yes| UWRITE --> UBACK
        UCONF -->|No| UBACK
        UC -->|6| UEXIT
        UBACK --> UP
    end

    subgraph CURRENCY["💱 Currency Exchange"]
        direction TD
        CIN(["📋 Main Menu · 9"])
        CM("💱 Currency Exchange menu")
        CC{"🔢 Which option?"}
        CVIEW("🌍 1 · List Currencies<br/>2 · Find by code or country")
        CRATE("📝 3 · Update Rate<br/>Get an existing currency code")
        CCONF{"❔ Confirm<br/>rate update?"}
        CSAVE("💾 Read and save new rate")
        CCALC("🧮 4 · Currency Calculator<br/>Read two currency codes and amount<br/>Show conversion via USD")
        CREPEAT{"🔁 Another<br/>calculation?"}
        CBACK("↩️ Press any key<br/>Return to Currency Exchange")
        CEXIT(["📋 Press any key<br/>Return to Main Menu"])

        CIN --> CM --> CC
        CC -->|1 or 2| CVIEW --> CBACK
        CC -->|3| CRATE --> CCONF
        CCONF -->|Yes| CSAVE --> CBACK
        CCONF -->|No| CBACK
        CC -->|4| CCALC --> CREPEAT
        CREPEAT -->|Yes| CCALC
        CREPEAT -->|No| CBACK
        CC -->|5| CEXIT
        CBACK --> CM
    end

    classDef decision fill:#26364a,stroke:#a8b6c9,color:#f1f5fa
    classDef error fill:#442735,stroke:#d698a9,color:#fff3f6
    classDef key fill:#183943,stroke:#7fcabc,color:#e8fff9
    class UP,UC,UCONF,CC,CCONF,CREPEAT decision
    class UD error
    class UIN,UM,UBACK,UEXIT,CIN,CM,CBACK,CEXIT key
```
