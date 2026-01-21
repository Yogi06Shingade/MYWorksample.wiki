The following user story provides a detailed description of the user registration process.  
# User Story

## Purpose
  As a new user of http://mywebsite.com/, a user must be able to register online so that user can create their login credentials without waiting to receive 
  login credentials via paper mail.

## Acceptance Criteria

   1. On **[http://mywebsite.com/](http://mywebsite.com)**, the system shall display a **‘Register’** hyperlink positioned immediately to the **left of  the ‘Login’** hyperlink (refer to Appendix 2: *‘Register’ Link Wireframe* and Appendix 3: *‘Register’ Link Data Table*).

   2. When the user clicks the **‘Register’** hyperlink, the system shall navigate the user to the **‘New User Registration’** page within the same browser window (refer to Appendix 4: *‘New User Registration’ Wireframe* and Appendix 5: *‘New User Registration’ Page Data Table*).

3. The system shall allow the user to enter the required registration information.

4. Upon clicking the **‘Register’** command button, the system shall perform the following validations:

   * All mandatory fields are completed
   * The email address is in a valid format
   * The email address is unique
   * The password meets the defined format requirements
   * The re-entered password matches the originally entered password

   4.1 If all validations are successful, the system shall navigate the user to the **‘Registration Complete’** page (refer to Appendix 6: *‘Registration Complete’ Wireframe* and Appendix 7: *‘Registration Complete’ Page Data Table*).

   4.2 If one or more validations fail, the system shall display appropriate **inline error messages** (refer to Appendix 8: *Inline Error Messages*).

5. When the user clicks the **‘Cancel’** command button, the system shall discard all entered data and navigate the user back to the **home page** (**[http://mywebsite.com/](http://mywebsite.com)**).


Appendix 1: ‘New User Registration’ Process Flow:

<img width="625" height="721" alt="image" src="https://github.com/user-attachments/assets/0c923069-1aa3-4682-9e4b-167edbddf309" />

<img width="625" height="721" alt="image" src="https://github.com/user-attachments/assets/d44e5f78-bd30-44ba-9509-2848f93b3b29" />

Appendix 2: Display ‘Registration’ Link wireframe1:

<img width="975" height="256" alt="image" src="https://github.com/user-attachments/assets/e7e809e9-a4a4-4ace-9b0c-0e8ab0aec105" />

Appendix 3: Data Table for ‘Registration’ Link:

| ID  | Field Name | Field Type | Content | Required Field | Notes |
|-----|-----------|-----------|---------|----------|----------|
| 1 |  Register | Hyperlink  |   N/A    | No       | On click, navigate the user to ‘New User Registration’ page in the same browser window. |

Appendix 4: ‘New User Registration’ Wireframe: 

<img width="613" height="620" alt="image" src="https://github.com/user-attachments/assets/dc4ccfb7-7bd4-468f-ab55-64b411b4db8a" />

| ID  | Field Name | Field Type | Content | Required Field | Notes |
|-----|-----------|-----------|---------|----------|----------|
| 1 |  New User Registration | Text |   N/A    | No       | Page Title |
| 2 |  * are required fields | Text |   N/A    | Yes       |   |
| 3 |  Email Address | Textbox |  Alpha Numeric with special characters    | Yes       | Min char: 6 Max char: 100 |
| 4 |  Password | Textbox |   Alpha Numeric    | Yes       | Data is encrypted Min char: 8 Max char: 16 |
| 5 |  Re-enter Password | Textbox |   Alpha Numeric   | Yes       | Data is encrypted Min char: 8 Max char: 16 |
| 6 |  Gender | Radio Button |   Male, Female    | No       | No default selection |
| 7 |  Security Question | Dropdown |   1) What is your pet’s name? 2) What is your best friend’s name? 3) What is your mother’s maiden name? |Yes| No default selection. Sort the questions in alphabetical order |
| 8 |  Security Answer | Textbox |   Alpha Numeric  | Yes   | Min char: 2 Max char: 36 |
| 9 |  Register | Command Button |   N/A    | N/A | On click, if all validations pass, navigate user to ‘Registration Complete’ page in the same browser, or else display inline error messages |
| 10 |  Cancel | Command Button |   N/A    | N/A | On click, discard the data entered and navigate the user to the home page. |

Appendix 6: ‘Registration Complete’ Wireframe:

<img width="611" height="250" alt="image" src="https://github.com/user-attachments/assets/4de7f4a4-9418-4365-bff3-ace4368ba67d" />

Appendix 7: ‘Registration Complete’ Page Data Table:

| ID  | Field Name | Field Type | Content | Required Field | Notes |
|-----|-----------|-----------|---------|----------|----------|
| 1 |  Registration Complete | Text |   N/A    | No       | Page Title |
| 2 |  Congratulations for completing online registration | Text |   N/A    | No   |   |
| 3 |  Please Login to manage your account | Hyperlink |  N/A    | No    | On click, navigate the user to ‘Login’ page in the same browser window |

Appendix 8: Inline Error Messages:

| Failed Validation  | Error Message Displayed |
|-----|-----------|
| All required data is entered |  <Data Field Name> is a required data. | 
| Email address is in a valid format |  Enter a valid email address. | 
| Email address is unique |  Email address entered is already associated with an active account | 
| Password entered is in a valid format |  Password must be between 8 and 16 characters | 
| Re-entered password matches the password entered |  Re-entered password does not match the password entered | 
