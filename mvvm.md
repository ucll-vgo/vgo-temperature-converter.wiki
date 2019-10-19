# MVVM

In the previous parts of this tutorial, we have refactored our code so as to split it up in independent modules:

* We have the `ITemperatureScale` classes, which represents "the essence" of the functionality of the application, i.e., it contains all logic related to converting temperature from one scale to another. Design-wise, this logic is made available through easy to use classes.
* We have our `MainWindow` class and corresponding XAML, which have the job of presenting the functionality visually to the user.
* We have the `ConverterViewModel` and `TemperatureScaleViewModel` classes. Their purpose was to allow the XAML to easily get access to the `ITemperatureScale` functionality. They act like some sort of adapters.

This structure is exactly the one prescribed by the MVVM pattern:

* The **model** contains all core logic.
* The **view** contains all code dealing with visualization.
* The **view model** provides a view-friendly interface to the model's functionality.

We can see these as layers:

* View
* View-Model
* Model

Layering is a well-known approach to achieve modularity, as long as we realize that layering is more than just tagging classes as being part of a specific layer. Layering implies a certain "dependency flow": any layer is not allowed to make use of anything resides in a higher layer:

* The model only knows itself. Any class/function/... can only make use of other classes/functions/... in the same layer. Of course, making use of the standard library (`string`, `List<T>`, ...) is also allowed.
* The view model knows the model: it can make full use of model classes/functions/...
* The view relies on the view model. Whether the view should access the model is a matter of debate. Design-wise, it is better if it refrained from interacting directly with the model, but sometimes pragmatic choices need to be made.

It is important that model be kept completely reusable: we should be able to incorporate it in any other codebase that requires temperature conversions, without having to add any other library.
Likewise, the view model should also be made as reusable as possible. Building different GUIs using different GUI libraries on top of it should be possible.
The view itself is application specific. The best we can achieve is to have it split up in reusable modules (this is still on our TODO-list.)

Currently, our application compiles to a single .exe file in which all three layers are stored. We would like to split this up in three separate files, one per layer:

* The model is a library, i.e., it cannot be run directly, it has no main entry point, etc. In the Windows-world, libraries are stored as .dll-files.
* The view model is also a library. Since it references the model, it will have to declare this dependency: "If you want to use me, you'll also add this other library named model.dll."
* The view is something the user can run. Therefore it needs to be an .exe. It needs to declare that it is dependent on both the model.dll  and the view-model.dll. It is also the only project that should depend on WPF.

> ## Exercise
>
> To achieve this separation:
>
> * In the solution explorer, right click on the solution TemperatureConverter (*not* the project).
> * In this context menu, choose "New Project".
> * From the list, pick Class Library. *Depending on the version of Visual Studio, you might have to make a choice between multiple types of Class Library. As of this writing, you should pick the ".NET Framework" one. If in doubt, ask the lecturer.*
> * Name it `Model`.
> * Visual Studio automatically adds a file, probably named `Class1.cs`. Remove it.
> * Repeat these steps, but use `ViewModel` as name.
> * `TemperatureScale.cs` currently resides in the `View`-project. Copy (drag and drop) it to the `Model` project and remove it from the `View` project.
> * Analogously, move `ViewModel.cs` to the `ViewModel` project.
> * Right-click on `ViewModel`&rightarrow;`References`, right-click Add Reference. Add a check mark to the `Model` project, to tell Visual Studio that `ViewModel` depends on `Model`.
> * `View` depends on `ViewModel`. Add a reference.

Check that everything works correctly by building the entire solution (`CTRL-SHIFT-B`).

> ## Exercise
>
>  Lastly, change the namespace names. Open `TemperatureScale.cs` from `Model` and notice the `namespace View` line. Replace `View` by `Model` (do not use refactoring as it will change too much.) Build the solution. Visual Studio will complain about `ViewModel.cs`. Open that file and add the appropriate `using` at the top of the file. Build to see if it works.
>
> Also change the namespace in `ViewModel.cs` to `ViewModel`. Make the necessary changes so that everything builds correctly.

Snapshot: `projects`

Dividing our project into several projects has the advantage that we now have "machine checked" dependencies: we have to explicitly declare which project relies on which other, and if we make a mistake, Visual Studio will complain about it. For example, we now know for certain that the model is not dependent on the view nor the view model. We should always endeavor the have the machine automatically check our work for us.