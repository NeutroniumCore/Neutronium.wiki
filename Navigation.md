# Basic Navigation

MVVM.CEF.Glue expose the HTMLWindow UserControl which expose an INavigationBuilder interface and implements INavigationSolver.

INavigationBuilder is meant to build the application routing by associating a viewmodel type to a specific HTML view. HTMLWindow exposes the public property INavigationBuilder NavigationBuilder. If the same ViewModel type can be displayed using diferent View you can use the Id string to discrimate the Views.

      public interface INavigationBuilder
      {
            void Register<T>(string iPath,string Id=null); 
            void RegisterAbsolute<T>(string iPath, string Id = null); 
            void Register<T>(Uri iPath, string Id = null); 
      }

Once the routing is done, you can navigate from ViewModel to ViewModel using the INavigationSolver interface implementes by the HTMLWindow:

      public interface INavigationSolver : IDisposable
      {
            bool UseINavigable { get; set; }
            Task NavigateAsync(object iViewModel, string Id = null, JavascriptBindingMode iMode = JavascriptBindingMode.TwoWay);
            event EventHandler<NavigationEvent> OnNavigate;
      }

The NavigateAsync method will find the HTLM page associated with the iViewModel using the INavigationBuilder resolution apply a binding beetween the View and the ViewModel using the corresponding iMode. As this task is asynchroneous the method return a task.
OnNavigate event is called everytime the ViewModel changes.
If UseINavigable is set to true and the ViewModel implements the INavigable interface the Navigation setter is called during navigation allowing that a ViewModel knows the INavigationSolver and use it to navigate to another ViewModel.

      public interface INavigable
      {
            INavigationSolver Navigation { get; set; }
      } 

# Transition

HTMLWindow UserControl embeds two customs WPFCEFBrowser used to ensure smooth transition between view: one is used to display the current view, the other is used when NavigateAsync is called: the next view is then loaded in the second WebControl, the ViewModel is then bound and finally this WebControl becomes visible.

During this process, it is possible to display javascript animation when one view is closing and when one View is first displayed.

To do so, you can use knoxkout custom binding: onopened and onclose. Ex:

      <div class="box" data-bind="onopened:OnEnter, onclose:OnClose"></div>

where: 
* OnEnter is a function receiving one unique argument which is the element that owns the binding. It is called when the HTLM View is displayed.
* OnClose is a function receiving as a first argument a callback to be called when the animation is over and as second argument the element that owns the binding. It is very important to always call the callback as the new View will only be displayed after the callback is called.

Ex:

      function OnEnter(element){
            $(element).addClass("boxanimated");
      }
      
      function OnClose(callback, element){
            $(element).removeClass("boxanimated");
            setTimeout(callback, 2000);
      }


Full example can be found in the projects: 
*      MVVM.CEF.Glue.AnimatedNavigation
*      MVVM.CEF.Glue.UI.Navigation
 