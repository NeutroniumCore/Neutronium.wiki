When creating a binding, Neutronium uses reflection to create a network of glue objects that map the viewmodel and create javascript object corresponding to the viewmodel.

Then the root javascript object is transformed by javascript framework adapter that:

      -create if necessary a new object: for example knockout adapter create a new object where all properties are mapped using ko.observable et ko.observableArray
      -subscribes to javascript changes calling C# method when changes are detected using framework listeners.
      -maps javascript object: that is register them to the glue objects so that any glueobject knows its javascript homolog.

Once this is done, events are listened on the C# and javascript side and update are made when changes appear.

You need to dispose the binding to remove all the events listening.

![](https://github.com/David-Desmaisons/Neutronium/blob/master/MVVMCG.png)