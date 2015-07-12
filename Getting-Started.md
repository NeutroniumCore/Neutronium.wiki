# Getting Started 

## Creating a binding

Use WPF CEFGlue:HTMLViewControl to create a binding. For example:

	<MVVM.CEFGlue:HTMLViewControl RelativeSource="src\index.html" />

This component will load local "src\index.html" HTML file and use the corresponding DataContext as a ViewModel just as standard WPF.


### To bind to the ViewModel in HTML

Add the following code in your HTLM:

`<script src="js/knockout.js" type="text/javascript"></script>`

`<script src="js/Ko_Extension.js" type="text/javascript"></script>`

Both javascript files are part of this project (you can update the knockout file to more recent version if you want - current version 3.1.0)


Then use [knockoutjs](http://knockoutjs.com/index.html) data-bind syntax to bind to the viewmodel.

_For property:_

          <span data-bind="text: Name">

_For Nested property:_

          <span data-bind="text: Child().Name">

_For command:_

         -use the custom command binding to bind Execute and CanExecute:
           <button data-bind="command: ChangeSkill">Click me</button>

        -use the custom execute binding to bind only Execute:
           <button data-bind="execute: ChangeSkill">Click me</button>