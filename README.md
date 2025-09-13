Here is a detailed description of  ATM Mini Project :

---

## ATM Mini Project – Detailed Description

### **Overview**
This ATM Mini Project simulates a simple ATM system using Python. It provides a console-based interface for users to log in with their credentials, check their account balance, withdraw cash, recover forgotten passwords, and logout. The system is designed for educational purposes and demonstrates basic concepts of user authentication, transaction handling, and menu-driven programming.

---

### **Main Features**

1. **User Authentication**
   - The project supports two hardcoded users: "Yogendra" and "Happy".
   - Each user has their own account number, password (PIN), balance, and OTP for password recovery.
   - Users must enter the correct user id, account number, and password to log in.

2. **Menu-Driven Operations**
   After successful login, users are presented with a menu offering the following options:
   - **Balance Enquiry**: Displays the current account balance.
   - **Cash Withdrawal**: Allows users to withdraw cash, validating that the withdrawal does not exceed the available balance.
   - **Forget Password**: Provides a simulated password recovery process via mobile number or email using OTP verification.
   - **Logout**: Ends the session, with confirmation and security advice.

3. **Password Recovery**
   - If a user selects "Forget Password", they can choose to receive their password via mobile or email.
   - An OTP is sent (simulated) and must be entered to complete the recovery process.
   - If the OTP is correct, a message is displayed indicating the password has been sent.

4. **Transaction Handling**
   - For withdrawals, the system checks if the requested amount is less than or equal to the current balance.
   - Successful transactions display updated balance, and unsuccessful attempts notify the user.

5. **Security Messages**
   - Upon logout, users are reminded not to share their passwords, mimicking real ATM security protocols.

---

### **Workflow**

1. **Card Insertion Prompt**
   - The program starts by asking the user to "Insert Your CARD", creating an authentic ATM experience.

2. **Login Screen**
   - Prompts the user for their user id, account number, and password.

3. **Login Validation**
   - Checks credentials against hardcoded arrays.
   - Displays a welcome message for the specific user if credentials match.

4. **Operations Menu**
   - Presents four options: Balance Enquiry, Cash Withdrawal, Forget Password, and Logout.
   - Each option leads to further prompts and actions.

5. **Error Handling**
   - Incorrect login details or menu choices are handled gracefully with appropriate error messages.
   - Incorrect OTP or recovery option selection prompts the user to login again.

---

### **Technical Details**

- **Programming Language**: Python
- **Libraries Used**: `numpy` (for array management), `time` (for simulating delays)
- **Data Storage**: User data is stored in numpy arrays for quick access.
- **Input/Output**: All interactions are through standard input and output (console).
- **No External Database**: All data is hardcoded and not persistent between runs.
- **No GUI**: The program runs in the command line.

---

### **Limitations & Improvements**

- **Hardcoded Users**: Only two users are supported; real-world systems require dynamic account management and data storage.
- **Security**: Passwords and OTPs are stored in plain arrays; no encryption.
- **No Actual Email/SMS Sending**: OTP and password recovery are simulated; no integration with real messaging services.
- **No Persistent Data**: Changes to balances or other data are not saved after program exit.
- **Error Handling**: Basic, could be improved with exception handling and input validation.

---

### **Educational Value**

This project is ideal for beginners learning:
- User input handling
- Conditional statements and loops
- Menu-driven programming
- Basic authentication logic
- Simulating real-world systems in code

---

### **Sample User Flow**

1. **Insert Card → Enter Credentials**
2. **Successful Login → Select Menu Option**
   - **Balance Enquiry**: Displays current balance.
   - **Cash Withdrawl**: Enter amount, transaction processed, new balance displayed.
   - **Forget Password**: Choose recovery method, enter OTP, receive simulated password.
   - **Logout**: Confirm, receive security advice.
3. **Incorrect Login or Action → Error Message**

-
