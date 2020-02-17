`Xgettext` utility extracts not only strings from `GetString()` calls. All initializations of `Text` properties will be taken in account and added into PO template file, too.

    label1.Text = "My string";

`GNU.Gettext.WinForms.dll` utility contains `Localizer` class to translate all text properties of the controls on the form including sub-controls. `Localizer` can also revert translated text values to their original state.

    // Place it in form constructor or in OnLoad() event handler
    GNU.Gettext.GettextResourceManager catalog = new GettextResourceManager("Examples.HelloForms.Messages");
    GNU.Gettext.WinForms.Localizer.Localize(this, catalog);

WinForms application under Linux

[[images/gettextnet-winforms01.png]]

[[images/gettextnet-winforms02.png]]

[[images/gettextnet-winforms03.png]]