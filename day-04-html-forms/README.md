
## Part D – Self-Assessment Questions

### 1. What is the purpose of the HTML form element?
The form element is used to collect user input and submit the entered data to a server for processing.

### 2. What is the difference between GET and POST?
- GET: Sends form data through the URL as query parameters. It is commonly used to retrieve information.
- POST: Sends form data in the request body. It is commonly used to submit or update information.

### 3. What is the difference between name and id?
- id: Uniquely identifies an HTML element within a page.
- name: Identifies the form field when its data is submitted.

### 4. Why is the name attribute important during form submission?
The name attribute acts as the key for form data. Without it, the input value is generally not included in the submitted form data.

### 5. What is the difference between radio buttons and checkboxes?
- Radio buttons: Allow the user to select only one option from a group.
- Checkboxes: Allow the user to select multiple options independently.

### 6. What is the difference between readonly and disabled?
- readonly: Prevents users from editing the field, but its value is submitted with the form.
- disabled: Prevents users from interacting with the field, and its value is not submitted.

### 7. What is the purpose of fieldset and legend?
- fieldset: Groups related form controls together.
- legend: Provides a title or caption for the fieldset.

### 8. What is the difference between required and placeholder?
- required: Makes a field mandatory before form submission.
- placeholder: Displays a temporary hint inside an input field.

### 9. What is the purpose of the pattern attribute?
The pattern attribute specifies a regular expression that the input value must match before the form can be submitted.

### 10. What is the difference between minlength and maxlength?
- minlength: Specifies the minimum number of characters allowed.
- maxlength: Specifies the maximum number of characters allowed.

### 11. What is the purpose of enctype?
The enctype attribute specifies how form data is encoded when submitted using POST. The value multipart/form-data is commonly used for file uploads.

### 12. What is the difference between select and datalist?
- select: Provides a dropdown containing predefined options.
- datalist: Provides suggested options while allowing users to enter their own values.

### 13. How does browser-native form validation work?
The browser automatically checks validation attributes such as required, type, min, max, minlength, maxlength and pattern before submission. If the input is invalid, it displays a validation message and prevents normal submission.

### 14. Why is client-side validation not sufficient for security?
Client-side validation can be bypassed or modified by users. Therefore, the server must also validate all submitted data to ensure security and accuracy.

### 15. What happens when a submit button is clicked?
When a submit button is clicked:
1. The browser checks the form fields for validation errors.
2. If validation fails, submission is stopped and an error message is displayed.
3. If validation succeeds, the browser collects the form data.
4. The data is submitted to the URL specified in the action attribute using the selected method.
