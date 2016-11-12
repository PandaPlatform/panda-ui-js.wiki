## Javascript interface + examples

formButton also provides a javascript interface where a developer can create form buttons on the client side dynamically.

```
// Create a form button in a single line
// Panda.Ui.Forms.Controls.FormButton.function(title, type, id, name, positive);
var fb = Panda.Ui.Forms.Controls.FormButton.function("Submit", "submit", "button_id", "", true);

// Append to form
$("form.userform").append(fb);
```