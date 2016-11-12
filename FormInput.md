## Javascript interface + examples

FormInput also provides a javascript interface where a developer can create form inputs on the client side dynamically. We do not recommend altering hidden values because the platform has a validation engine which validates the inputs created in the server side.

```
// Create a form input in a single line
// Panda.Ui.Forms.Controls.FormInput.create(type, name, id, value, required);
var fi = Panda.Ui.Forms.Controls.FormInput.create("text", "username", "input_id", "john", "input_class");

// Append to form
$("form.userform").append(fi);
```