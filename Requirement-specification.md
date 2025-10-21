

## 1. Functional Requirements

### 📄 Use Case – Validate Multiple inputfields

- **Actor:** User  
- **Goal:** Able to check format of password, phonenumber, personalnumber, date and emailaddresses.
- **Scenario:**
  #### 1. The user enters data in any of the fields.
  #### 2. The system validates the input using the validator-sv module.
  #### 3. Background color changes to lightgreen if OK.
  #### 4. Counter increase for every time it's validated correctly.

| ID | Name | Type | Status | Clear Description | Testable | Priority |
|----|------|------|--------|-------------------|----------|----------|
| [001](../test-specification#tc11-Validate-password) | Validate Password | Functional | :white_check_mark: Tested| Enter password in field. | Verify color changes.  | High |
| [002](../test-specification#tc12-Validate-Swedish-phonenumber)| Validate PhoneNumber| Functional | :white_check_mark: Tested| Enter phonenumber in field. | Verify color changes. | High |
| [003](../test-specification#tc13-Validate-Swedish-personalnumber)| Validate PersonalNumber| Functional | :white_check_mark: Tested| Enter personal number in field. | Verify color changes. | High |
| [004](../test-specification#tc14-Validate-date)| Validate Date| Functional | :white_check_mark: Tested| Enter Date in field. | Verify color changes. . | High |
| [005](../test-specification#tc15-Validate-Emailaddress)| Validate Email| Functional | :white_check_mark: Tested| Enter emailaddress in field. | Verify color changes. | High |
| [006](../test-specification#tc16-Successful-searches-counter)| Logger counter| Functional | :white_check_mark: Tested| Logger counter updates. | Verify logger counter updates when entering correct data in any field. | Medium|
| [007](../test-specification#tc21-Logger-updates-globally)| Global Logger| Functional | Not implemented | Make Logger counter global | Verify logger counter updates when another user enters correct data in any field. | Low|


---

## 2 🔄 Version Control

- **Strategy:** Git with GitHub as remote repository  
- **Workflow:** Git Flow model  
  - `main` = stable releases  
  - Feature branches for new functionality
---

