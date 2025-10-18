

## 1. Functional Requirements

### 📄 Use Case – Validate Multiple inputfields

- **Actor:** User  
- **Goal:** Able to check format of password, date, phonenumber, personalnumber and emailaddress.
- **Scenario:**
  #### 1. The user enters data in any of the fields.
  #### 2. The system validates the input using the validator-sv module.
  #### 3. Background color changes to lightgreen if OK.

| ID | Name | Type | Status | Clear Description | Testable | Priority |
|----|------|------|--------|-------------------|----------|----------|
| 001 | Validate Password | Functional | :white_check_mark: Tested| Enter password in field. | Verify color changes.  | High |
| 002 | Validate PhoneNumber| Functional | :white_check_mark: Tested| Enter phonenumber in field. | Verify color changes. | High |
| 003 | Validate PersonalNumber| Functional | :white_check_mark: Tested| Enter personal number in field. | Verify color changes. | High |
| 004 | Validate Date| Functional | :white_check_mark: Tested| Enter Date in field. | Verify color changes. . | High |
| 005 | Validate Email| Functional | :white_check_mark: Tested| Enter emailaddress in field. | Verify color changes. | High |
| 006 | Logger counter| Functional | :white_check_mark: Tested| Logger counter updates. | Verify logger counter updates when entering correct data in any field. | Medium|
| 007 | Global Logger| Functional | Not implemented | Make Logger counter global | Verify logger counter updates when another user enters correct data in any field. | Low|


---

## 2. Non-Functional Product Requirements

### 🔧 Quality Requirements

| Requirement       | Description                                             | Testability                                  |
|-------------------|---------------------------------------------------------|----------------------------------------------|
| **Availability**  | The application should be accessible via modern browsers. | Manually tested in multiple browsers.        |
| **Performance**   | Color changes should load within 2 seconds.               | Measure load time using browser dev tools.   |
| **Usability**     | The UI should be clear with intuitive navigation.         | User testing and feedback.                   |


---

## 3. Non-Functional Organizational Requirements

### 3.1 🔄 Version Control

- **Strategy:** Git with GitHub as remote repository  
- **Workflow:** Git Flow model  
  - `main` = stable releases  
  - Feature branches for new functionality
---

