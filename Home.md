Welcome to the Neutronium wiki!

# Getting started

The best way to start with Neutronium is to download template C# solution [from visual studio gallery](https://visualstudiogallery.msdn.microsoft.com/c7679997-e25b-4a79-a65f-30758fb756d8).

Template application will install nuget dependencies and scaffold a very simple solution including simple View HTML and View Model.

![solution](https://raw.githubusercontent.com/David-Desmaisons/Neutronium/master/Documentation/GetStarted/Solution.png)

Neutronium applications are WPF application:
* App sets-up Chromium initialization and deals with clean-up on closing application
* MainWindow contains an unique UserControl: Neutronium HTMLViewControl
```HTML
<Grid>
    <WPF:HTMLViewControl IsDebug="True" RelativeSource="View\MainView.html" HorizontalAlignment="Stretch" VerticalAlignment="Stretch"/>
</Grid>
```
RelativeSource reference path to HTML.

**Important**: All files used by Neutronium such as HTML, CSS and javascript should be of type _Content_ with _Copy Always_ as copy to output property.


## Creating a binding

The HTMLViewControl will load local "View\MainView.html" HTML file and use the corresponding DataContext as a ViewModel just as standard WPF.

## To bind to the ViewModel in HTML

HTML view files will treat DataContext ViewModel as 



### [knockout Binding and knockout custom binders](https://github.com/David-Desmaisons/Neutronium/wiki/Vue)

### [Vue Binding Vue knockout custom binders](https://github.com/David-Desmaisons/Neutronium/wiki/Knouckout)

### [Binding in Depth](https://github.com/David-Desmaisons/Neutronium/wiki/Binding in Depth)

### [Debugging](https://github.com/David-Desmaisons/Neutronium/wiki/Debug)

### [Navigation API](https://github.com/David-DesmaisonsNeutronium/wiki/Navigation)

### [How it works](https://github.com/David-Desmaisons/Neutronium/wiki/How-it-works)


         