## FormElement
FormElement also provides a javascript interface where a developer can create form items on the client side dynamically.
```
// Create a form item in a single line
// Panda.Ui.Forms.Controls.FormElement.create(tag, name, id, value, itemClass);
var fi = Panda.Ui.Forms.Controls.FormElement.create("input", "username", "item_id", "john", "item_class");

// Append to form
$("form.userform").append(fi);
```