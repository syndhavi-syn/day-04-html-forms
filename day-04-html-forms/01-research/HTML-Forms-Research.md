# HTML Forms – Research

## 1. HTML Form Fundamentals

HTML forms are used to collect information from users, such as names, email addresses, passwords and other details.

- `<form>` – Creates a form.
- `action` – Specifies where form data is sent.
- `method` – Specifies how data is sent.
- GET – Sends data through the URL.
- POST – Sends data through the request body.
- `enctype` – Specifies how form data is encoded.
- `target` – Specifies where the response opens.
- `autocomplete` – Enables browser autofill suggestions.

## 2. HTML Input Types

The `<input>` element allows users to enter or select information.

Common input types:

- `text` – Text input.
- `password` – Password input.
- `email` – Email address.
- `number` – Numerical values.
- `tel` – Telephone number.
- `url` – Website address.
- `search` – Search field.
- `date`, `time`, `month`, `week` – Date and time selection.
- `checkbox` – Multiple selections.
- `radio` – Single selection.
- `file` – File upload.
- `color` – Color selection.
- `range` – Slider.
- `hidden` – Hidden form value.
- `submit` – Submits the form.
- `reset` – Resets form values.
- `button` – General-purpose button.

## 3. Form Attributes

Form attributes control how input fields behave.

- `required` – Makes a field mandatory.
- `placeholder` – Displays a hint.
- `value` – Sets an initial value.
- `name` – Identifies submitted data.
- `id` – Uniquely identifies an element.
- `readonly` – Prevents editing.
- `disabled` – Disables a field.
- `checked` – Selects a checkbox or radio button by default.
- `selected` – Selects a dropdown option by default.
- `multiple` – Allows multiple selections.
- `min` and `max` – Set value limits.
- `minlength` and `maxlength` – Set text length limits.
- `step` – Sets numerical intervals.
- `pattern` – Defines an input format.
- `accept` – Specifies accepted file types.
- `autofocus` – Automatically focuses a field.
- `autocomplete` – Enables autofill.

## 4. Form Structure and Grouping

HTML provides elements to organize form fields.

- `<label>` – Describes an input field.
- `<fieldset>` – Groups related fields.
- `<legend>` – Gives a title to a fieldset.
- `<select>` – Creates a dropdown.
- `<option>` – Defines dropdown choices.
- `<optgroup>` – Groups dropdown options.
- `<textarea>` – Accepts multiple lines of text.
- `<datalist>` – Provides input suggestions.
- `<output>` – Displays calculation results.

## 5. HTML Native Validation

HTML provides built-in validation to check user input before form submission.

Common validation methods:

- `required` – Checks whether a field is filled.
- `type="email"` – Checks basic email format.
- `type="url"` – Checks URL format.
- `minlength` – Checks minimum text length.
- `maxlength` – Checks maximum text length.
- `min` and `max` – Restrict numerical values.
- `pattern` – Checks input against a specified format.

Browsers automatically display validation messages when invalid information is entered.

## 6. Form Accessibility

Form accessibility makes forms easier for everyone to use.

Important practices:

- Provide labels for all form fields.
- Use unique IDs.
- Associate labels with inputs using `for` and `id`.
- Support keyboard navigation.
- Group related fields using fieldset and legend.
- Provide clear instructions.
- Explain required fields.
- Use meaningful error messages.

## Conclusion

HTML forms help websites collect and submit user information. Understanding form elements, input types, attributes, validation and accessibility helps developers create effective and user-friendly forms.

## References

1. https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Forms
2. https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/form
3. https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/input