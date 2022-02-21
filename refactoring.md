# Refactoring

## Modules

It is now time to spend more time on the design of our application. In general, you want everything to be as *modular* as possible, by which we mean that you want to divide your code in independent parts.

Note that "module" can mean a lot of things. For our purposes, we'll say a module is "a group of things that belong together". A module has an "inside" part that's hidden, and a "outside" part that's meant to be used by other modules.

It is important to realize that modules can exhibit a hierarchical structure. For example, consider the world around you. Let's say (for simplicity) that at the lowest level we have atoms. There are many kinds (e.g., hydrogen, oxygen, carbon, &hellip;) and each atom is a little module on its own. We can then start grouping atoms together in molecules (e.g. two hydrogen and oxygen &rightarrow; water, oxygen + carbon + hydrogen &rightarrow; alcohol). These molecules are also modules. Put those together with some other molecules and they form a cell. Many cells together form organs and many organs together form a human being. In other words, molecules work with other modules to form new, larger modules.

In object oriented programming languages, modules similarly take multiple forms. Expressions form statements, statements form method, methods form classes, classes form hierarchies, etc.

Let's now try to identify the different modules our application comprises and see if we can make their boundaries more explicit.

## Temperature Scales

We have three temperature scales. The Kelvin one is very implicit as it only exists in the form of a binding between a text box and a slider. The other two take the form of `IValueConverter`s, but this is hardly clean design. It'd be better if we had three "modules", each corresponding to a scale, that are explicitly related to each other. Projected on OO concepts, we could have an abstract supertype with three subclasses.

We focus on the supertype first. Given that we work in C#, it makes the most sense to make it an interface as that gives us the most flexibility. We'll call the interface `ITemperatureScale`, in accordance with the naming conventions of C#. Create a file `TemperatureScale.cs` and add the following code to it:

```cs
public interface ITemperatureScale
{

}
```

In order to determine what methods an interface should contain, we need to ask ourselves the question "How will we use temperature scale objects?"

First, we show the each scale's name (`Celsius`, `Fahrenheit`, `Kelvin`), so it would make sense to have a temperature scale be able to tell us its name.

```diff
    public interface ITemperatureScale
    {
+       string Name { get; }
    }
```

Next, we need to make it possible to convert temperatures from one scale to another.
We could implement all conversions:

* &deg;K &rightarrow; K
* &deg;K &rightarrow; &deg;F
* &deg;K &rightarrow; &deg;C
* &deg;F &rightarrow; K
* &deg;F &rightarrow; &deg;F
* &deg;F &rightarrow; &deg;C
* &deg;C &rightarrow; K
* &deg;C &rightarrow; &deg;F
* &deg;C &rightarrow; &deg;C

You might think the K &rightarrow; K, &deg;C &rightarrow; &deg;C and &deg;F &rightarrow; &deg;F are redundant, but they would make things easier for the users of the interface: *any* two conversions will work. There's no invalid special cases (i.e. the x &rightarrow; x) ones to deal with in separate code. The less `if`s you need, the better.

This means we need 9 conversions, which is a bit much. Say we want to add a scale and the number of conversions grows to 16, 25, 36, 49, &hellip; Luckily, there's a better way to deal with this kind of situation: we choose one "main temperature scale" and we only convert from and to that scale. Let's use Kelvin as our main scale, and we only need the following conversions:

* &deg;K &rightarrow; K
* &deg;K &rightarrow; &deg;F
* &deg;K &rightarrow; &deg;C
* &deg;F &rightarrow; K
* &deg;C &rightarrow; K

Instead of 9 conversions, we only need 5. If more scales were added, the number of conversions needed would grow much more slowly: 7, 9, 11, 13, &hellip;

So, let's equip `ITemperatureScale` with methods to convert from and to our "central scale", i.e., Kelvin.

```diff
    public interface ITemperatureScale
    {
        string Name { get; }

+       double ConvertToKelvin(double temperature);
+       double ConvertFromKelvin(double temperature);
    }
```

Snapshot: `ITemperatureScale`

> ## Exercise
>
> In `TemperatureScale.cs`, define a class `KelvinTemperatureScale` that implements `ITemperatureScale`.
> Each conversion method receives a temperature in Kelvin and is supposed to convert it into Kelvin, so it's normal that both these methods are indeed that simple.

Snapshot: `kelvin-temperature-scale`

> ## Exercise
>
> Implement `CelsiusTemperatureScale`.

Snapshot: `celsius-temperature-scale`

> ## Exercise
>
> Implement `FahrenheitTemperatureScale`.

Snapshot: `fahrenheit-temperature-scale`

> ## Exercise
>
> Replace `CelsiusConverter` and `FahrenheitConverter` by a single class `TemperatureConverter` that relies on a `ITemperatureScale` to perform the conversion. You might have trouble updating the XAML so that the bindings make use of this new class; that is ok, it is explained below.
>
> Note that, in order to be able to make use of it from within the XAML file, the `TemperatureConverter` class should:
>
> * have a default constructor (i.e., a constructor taking no parameters);
> * have a public property giving read/write access to the temperature scale; call this property `TemperatureScale`.
>
> *Important* Due to a mistake in the git repo (which has been fixed but probably after you've started working on this tutorial), the project's name is not `View` but `TemperatureConverter`. This causes the default namespace to also be called `TemperatureConverter`, meaning you now have both a class and a namespace with the same name. This can cause C# to get confused. To remedy this, give the class a different name (e.g. `TempConverter`).

To make use of this new converter, perform the following changes:

```diff
-   <local:CelsiusConverter x:Key="celsiusConverter" />
+   <local:TemperatureConverter x:Key="celsiusConverter">
+       <local:TemperatureConverter.TemperatureScale>
+           <local:CelsiusTemperatureScale />
+       </local:TemperatureConverter.TemperatureScale>
+   </local:TemperatureConverter>
```

Objects created from within XAML are required to have a default constructor because there is no way to pass along arguments. Configuring the object must be done through properties; this is the reason you needed to make a public settable property `TemperatureScale`.

> ## Exercise
>
> Replace the `FahrenheitConverter` resource by a `TemperatureConverter`.

Verify that everything still works as intended.

Snapshot: `temperature-converter`.

## Observability

Currently, our GUI is structured as follows:

* Centrally, we have the slider. Its value represents a temperature in Kelvin.
* Around the slider, we have three "views" (i.e., text boxes) of this temperature. These text boxes are all bound to the slider, using an `IValueConverter` to convert the temperature into the appropriate scale.

This design is flawed: it is not "natural" that information is stored like this in a control (the slider). Say we wish to modify the GUI so that there's no more slider:

* All text box-slider bindings must be redirected.
* If we were to need to know the currently selected temperature in our C# code, we'd have used `slider.Value`. A change to the GUI would lead to a hunt for all these `slider.Value` occurrences.

A central rule in software design is that changes should not cause you to have to perform modifications to your code all over the place. So, how do we fix this problem?

The problem is due to the fact that the slider stands central: everything revolves around it. If it changes, everything needs to change with it. We reorganize things as follows:

* We introduce a property `TemperatureInKelvin` which becomes our new storage for the current temperature.
* The slider and text boxes are all bound to this new property.

Add the following code to the `MainWindow` class:

```cs
public double TemperatureInKelvin { get; set; }
```

To redirect all bindings to `TemperatureInKelvin`, we need to be able to express that this property is located in `MainWindow`. Let's therefore give the window a name:

```diff
    <Window x:Class="View.MainWindow"
            xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
            xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
            xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
            xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
            xmlns:local="clr-namespace:View"
            mc:Ignorable="d"
+           x:Name="mainWindow"
            Title="MainWindow" Height="350" Width="525">
```

Update the bindings. For example, for Celsius:

```diff
    <TextBox Grid.Row="1"
                Style="{StaticResource textBoxStyle}"
                Text="{Binding
-                          ElementName=slider,
-                          Path=Value,
+                          ElementName=mainWindow,
+                          Path=TemperatureInKelvin,
                           Converter={StaticResource celsiusConverter}, UpdateSourceTrigger=PropertyChanged}" />
```

Bind the slider's value:

```diff
    <Slider x:Name="slider"
+           Value="{Binding ElementName=mainWindow, Path=TemperatureInKelvin}"
            Minimum="0"
            Maximum="1000" />
```

Run the application and move the slider around. The text boxes are supposed to change, but they don't. We broke something. Why doesn't this work? Let's do some debugging.

We wish to know if the slider does indeed update `TemperatureInKelvin`. Expand the property as follows:

```diff
-   public double TemperatureInKelvin { get; set; }

+   private double temperatureInKelvin;

+   public double TemperatureInKelvin
+   {
+       get
+       {
+           return temperatureInKelvin;
+       }
+       set
+       {
+           temperatureInKelvin = value;
+       }
+   }
```

Note that this rewrite does not change a thing: `{ get; set; }` is merely a shorthand notation, which the compiler expands into a full getter and setter, just as we now did ourselves.

Let's have the setter generate some message each time it is called. Using a `MessageBox` is of course possible, but rather clumsy. Let's use something more appropriate.

```diff
At top of the file

+   using System.Diagnostics;


In the MainWindow class

    public double TemperatureInKelvin
    {
        get
        {
            return temperatureInKelvin;
        }
        set
        {
+           Debug.WriteLine($"Temperature set to {value}");
            temperatureInKelvin = value;
        }
    }
```

Run the program in debug mode (F5, or the "Start" button in the top toolbar). Make sure the Output pane is visible (Menu: Debug &rightarrow; Windows &rightarrow; Output). Move the slider in your application and notice how messages are printed whenever you move the slider. We now know that the slider binding works correctly. For some reason the text boxes don't seem to update.

The reason is simple: how are they supposed to know `TemperatureInKelvin` has changed? Should take check at regular intervals? That would be very inefficient. What we would prefer is that notifications are sent out each time `TemperatureInKelvin` changes, so that interested parties can act accordingly. This sounds like a job for the 'Observer Design Pattern'. Luckily, C# has this functionality built in: events.

We cannot just declare any event and expect that text boxes will know to subscribe to it. Instead, WPF defines an interface `INotifyPropertyChanged` that declares an event named `PropertyChanged`. Bindings know this event: if they can find it, they will automatically make use of it to receive notifications about changes.

Let `MainWindow` implement this interface:

```diff
At the top of the file

+   using System.ComponentModel;


At the top of the class MainWindw

-   public partial class MainWindow : Window
+   public partial class MainWindow : Window, INotifyPropertyChanged


Add the member to MainWindow

+   public event PropertyChangedEventHandler PropertyChanged;
```

The event `PropertyChanged` is the implementation of `INotifyPropertyChanged`. You can use it broadcast information about changes in `MainWindow`s properties. Let's do this now:

```diff
    public double TemperatureInKelvin
    {
        get
        {
            return temperatureInKelvin;
        }
        set
        {
-           Debug.WriteLine($"Temperature set to {value}");
            temperatureInKelvin = value;

+           if (PropertyChanged != null)
+           {
+               PropertyChanged(this, new PropertyChangedEventArgs(nameof(TemperatureInKelvin)));
+           }
        }
    }
```

A few explanations:

* The first argument (`this`) indicates whose property has been changed.
* The second argument is a `PropertyChangedEventArgs` object, which takes the name of the property that has changed. This is a `string`, and we could have simply put `"TemperatureInKelvin"`. However, using `nameof(TemperatureInKelvin)` is much more robust: if we were to refactor-rename `TemperatureInKelvin`, the IDE understands this argument has to change too. If it had been a simple string, the IDE would simply ignore it during refactoring.

Since `null` checks are relatively common, C# introduced the "null conditional operator" `?.`. The syntax `obj?.Method(args)` calls `Method` and `obj` *only if* `obj` is not `null`.
Make use of this shortened version:

```diff
    public double TemperatureInKelvin
    {
        get
        {
            return temperatureInKelvin;
        }
        set
        {
-           Debug.WriteLine($"Temperature set to {value}");
            temperatureInKelvin = value;

-           if (PropertyChanged != null)
-           {
-               PropertyChanged(this, new PropertyChangedEventArgs(nameof(TemperatureInKelvin)));
-           }
+           PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(nameof(TemperatureInKelvin)));
        }
    }
```

Run the program. Everything should function properly now. The morality of this subsection is: if you want a binding to work, make sure the binding knows *when* it needs to be updated. Whatever you bind too, it must be *observable*, i.e. there must be a way for a binding to be able to subscribe itself to some change notification system. If your GUI does not seem to respond to changes, it is often due to the fact that whatever you're binding to is not observable. Later, we will introduce `Cell`s that simplify the process of making things observable.

Snapshot: `temperature-in-kelvin`.


## DataContext

In this subsection, we introduce `DataContext`s. This is a very important concept, so make sure you read the following thoroughly. Even more thoroughly than the rest, anyway.

Until now, our bindings have always been of the form

```xaml
<Control P="{Binding ElementName=O, Path=Q}" />
```

meaning: "Property `P`'s value must remain synchronized with that other object `O`'s property `Q`. Here, `ElementName` must refer to some element declared in that same XAML. This is a bit restrictive.

What would happen if we omit the `ElementName`? You could think this is simply an error, but instead, WPF will simply use a "default object" in which to look for the path `Q`. This default object is the control's `DataContext`. Let's put this into practice:

```diff
In MainWindow's constructor:

    public MainWindow()
    {
        InitializeComponent();

+       slider.DataContext = this;
    }


In MainWindow.xaml:

    <Slider x:Name="slider"
-           Value="{Binding ElementName=mainWindow, Path=TemperatureInKelvin}"
+           Value="{Binding Path=TemperatureInKelvin}"
            Minimum="0"
            Maximum="1000" />
```

Run the program again to check if it still works. It should.

Admittedly, this change is hardly impressive. We achieved the same thing in a slightly different way. But let's persevere.

We *could* make the same change to every text box, i.e., name them, set their `DataContext` to the `MainWindow` object and alter their binding. While this is possible, it's a rather ugly solution, since it requires us to set the `DataContext` of every control with a binding. If the XAML changes, our code must change with it. This is of course, a Bad Thing (tm).

Instead, we can make use of a `DataContext`'s peculiar behavior: if a control has no `DataContext` is, it "inherits" it from its parent control. This means we don't need to set the `DataContext` for each control separately; just setting it at the `MainWindow` level will suffice.

```diff
MainWindow constructor

    public MainWindow()
    {
        InitializeComponent();

-       slider.DataContext = this;
+       this.DataContext = this;
    }

Repeat for each text box

    <TextBox Grid.Row="1"
                Style="{StaticResource textBoxStyle}"
                Text="{Binding
-                          ElementName=mainWindow,
                           Path=TemperatureInKelvin,
                           Converter={StaticResource celsiusConverter},
                           UpdateSourceTrigger=PropertyChanged}" />

```

Check that everything is functional.

Snapshot: `data-context`

## ViewModels

The `TemperatureInKelvin` property now resides in the `MainWindow` class. There's actually no good reason to put it in there. If we were to reorganize our GUI, we would have to move the `TemperatureInKelvin` along with the `PropertyChanged` logic. Admittedly, this isn't much work, but remember that we're only making a tiny application. In larger applications, there might be many more such code to move around.
There are more advantages to extract it and move it elsewhere, but these will become only apparent later.

Luckily, moving it in another class is not much work.

> ## Exercise
>
> * Create a new file `ViewModel.cs`.
> * In this file, create a new class `ConverterViewModel`.
> * Move all `TemperatureInKelvin` related code to this class. This includes the field, the actual property, the `INotifyPropertyChanged` interface.
> * Remove the `INotifyPropertyChanged` functionality from the `MainWindow` class.
> * In the `MainWindow` constructor, set the `MainWindow`s `DataContext` to a new instance of `ConverterViewModel`.

Snapshot: `converter-view-model`

Currently, the XAML file still "knows" about the temperature scales. It knows there are three scale (because the grid containing the text block and text box are repeated thrice), it knows the names of the scales (hardcoded as `TextBlock.Text`), and it knows which converters to use. It'd be better if we could decouple the XAML from this information. We just give it a list of objects containing all information pertaining to the different scales, and based on that the XAML should create all necessary controls. To this end, WPF offers the `ItemsControl`.

Before introducing the `ItemsControl`, we need to move the scale-specific information away from the XAML. We already have the `ITemperatureScale` subclasses, and technically, they do contain all necessary code. However, they expose their logic in a form that is not directly consumable by XAML. We need some form of adapter class. This happens to be the exact purpose of view models.

For each temperature scale, we make a separate view model object. This will contain all necessary information needed by the GUI. This includes:

* The name of the scale.
* A `Temperature` property expressing the temperature in the corresponding scale.
  * It should have a getter: we do want to bind the text box on it.
  * It should have a setter: whenever the user modifies the contents of the text box, this property should be updated.
  * It should be observable: when the user moves the slider, each scale's `Temperature` will change. The text boxes need to be notified of this.

We may need three separate view model *objects*, but all three can belong to the same class, say `TemperatureScaleViewModel`. Remember: all scale-specific logic is already contained within a `ITemperatureScale` subclass; we need only expose it in a XAML-friendly manner. Let's start by writing a skeleton. Add the following code in `ViewModel.cs`:

```cs
public class TemperatureScaleViewModel : INotifyPropertyChanged
{
    private readonly ITemperatureScale temperatureScale;

    public TemperatureScaleViewModel(ITemperatureScale temperatureScale)
    {
        this.temperatureScale = temperatureScale;
    }

    public string Name => temperatureScale.Name;

    public double Temperature { get; set; }
}
```

We need three such objects. We can put these in `ConverterViewModel`: it can act as the "parent view model" that has the three scales as children:

```diff
    public class ConverterViewModel : INotifyPropertyChanged
    {
        private double temperatureInKelvin;

        public event PropertyChangedEventHandler PropertyChanged;

        public ConverterViewModel()
+       {
+           this.Kelvin = new TemperatureScaleViewModel(new KelvinTemperatureScale());
+           this.Celsius = new TemperatureScaleViewModel(new CelsiusTemperatureScale());
+           this.Fahrenheit = new TemperatureScaleViewModel(new FahrenheitTemperatureScale());
+       }

        public double TemperatureInKelvin
        {
            get
            {
                return temperatureInKelvin;
            }
            set
            {
                temperatureInKelvin = value;

                PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(nameof(TemperatureInKelvin)));
            }
        }

+       public TemperatureScaleViewModel Kelvin { get; }

+       public TemperatureScaleViewModel Celsius { get; }

+       public TemperatureScaleViewModel Fahrenheit { get; }
    }
```

Next comes the tricky part. Whenever `ConverterViewModel`'s `TemperatureInKelvin` is changed, the three `TemperatureScaleViewModel`s should be updated. But a change in a `TemperatureScaleViewModel` should cause a change in `ConverterViewModel`. If we're not careful, we'll end up with infinite loops.

We can solve this problem in exactly the same way as before: we pick some "central temperature authority" and all others must delegate to it. `ConverterViewModel`'s `TemperatureInKelvin` property will do fine for this job.
As a consequence, in order to access this central authority, the `TemperatureScaleViewModel`s need a link back to `ConverterViewModel`. We apply to following changes:

```diff
    public class TemperatureScaleViewModel
    {
+       private readonly ConverterViewModel parent;

        private readonly ITemperatureScale temperatureScale;

-       public TemperatureScaleViewModel(ITemperatureScale temperatureScale)
        public TemperatureScaleViewModel(ConverterViewModel parent, ITemperatureScale temperatureScale)
        {
+           this.parent = parent;
            this.temperatureScale = temperatureScale;
        }

        public string Name => temperatureScale.Name;

        public double Temperature
        {
            get
            {
                return temperatureScale.ConvertFromKelvin(parent.TemperatureInKelvin);
            }
            set
            {
                // TODO
            }
        }
    }
```

Using this setup, whenever someone reads a `TemperatureScaleViewModel`s `Temperature` property, the central authority is consulted. It returns the temperature in Kelvin, which is then converted using the `ITemperatureScale`.

We've now handled the getter part of `Temperature`. We still need to make in settable and observable.

Making it settable is easy: whenever someone wishes to set `Temperature`, the given value should be converted into Kelvin and delivered to the central authority:

```diff
    public class TemperatureScaleViewModel
    {
        private readonly ConverterViewModel parent;

        private readonly ITemperatureScale temperatureScale;

        public TemperatureScaleViewModel(ConverterViewModel parent, ITemperatureScale temperatureScale)
        {
            this.parent = parent;
            this.temperatureScale = temperatureScale;
        }

        public string Name => temperatureScale.Name;

        public double Temperature
        {
            get
            {
                return temperatureScale.ConvertFromKelvin(parent.TemperatureInKelvin);
            }
            set
            {
-               // TODO
+               parent.TemperatureInKelvin = temperatureScale.ConvertToKelvin(value);
            }
        }
    }
```

Lastly, let's take on observability. The outside world (i.e. the binding which we'll use in the XAML file) needs a way to subscribe itself as an observer of `Temperature`. Again, we do this by implementing `INotifyPropertyChanged`:

```diff
-   public class TemperatureScaleViewModel
+   public class TemperatureScaleViewModel : INotifyPropertyChanged
    {
        private readonly ConverterViewModel parent;

        private readonly ITemperatureScale temperatureScale;

        public TemperatureScaleViewModel(ConverterViewModel parent, ITemperatureScale temperatureScale)
        {
            this.parent = parent;
            this.temperatureScale = temperatureScale;
        }

        public string Name => temperatureScale.Name;

        public double Temperature
        {
            get
            {
                return temperatureScale.ConvertFromKelvin(parent.TemperatureInKelvin);
            }
            set
            {
                parent.TemperatureInKelvin = temperatureScale.ConvertToKelvin(value);
            }
        }

+       public event PropertyChangedEventHandler PropertyChanged;
    }
```

It might be tempting to add code to call `PropertyChanged` in `Temperature`'s setter. This will not work however. Consider the situation where the slider is moved:

* The binding will set `ConverterViewModel`s `TemperatureInKelvin` to the new value.
* `TemperatureInKelvin`'s setter will notify its observers of the change.

As you see, `TemperatureScaleViewModel.Temperature`'s setter is never called.

What we need is to have `TemperatureScaleViewModel` be notified of changes in the central authority. When that changes, its own temperature changes also.

```diff
    public class TemperatureScaleViewModel : INotifyPropertyChanged
    {
        private readonly ConverterViewModel parent;

        private readonly ITemperatureScale temperatureScale;

        public TemperatureScaleViewModel(ConverterViewModel parent, ITemperatureScale temperatureScale)
        {
            this.parent = parent;
            this.temperatureScale = temperatureScale;

+           this.parent.PropertyChanged += TemperatureUpdated;
        }

        public string Name => temperatureScale.Name;

        public double Temperature
        {
            get
            {
                return temperatureScale.ConvertFromKelvin(parent.TemperatureInKelvin);
            }
            set
            {
                parent.TemperatureInKelvin = temperatureScale.ConvertToKelvin(value);
            }
        }

        public event PropertyChangedEventHandler PropertyChanged;

+       private void TemperatureUpdated(object sender, PropertyChangedEventArgs args)
+       {
+           PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(nameof(Temperature)));
+       }
    }
```

Take a good look at the added code; it is very important that you understand it fully.
We can subscribe to changes in the central authority using `parent.PropertyChanged`, by adding the `TemperatureUpdated` method to the list of observers. This means that whenever a change occurs, `TemperatureUpdated` will be called. We know that when that happens, the `TemperatureScaleViewModel`s own `Temperature` also changes, meaning we need to notify in our turn all interested parties.
If it isn't clear how this works, you should ask for extra explanations.

We can clean up the code a bit:

```diff
    public class TemperatureScaleViewModel : INotifyPropertyChanged
    {
        private readonly ConverterViewModel parent;

        private readonly ITemperatureScale temperatureScale;

        public TemperatureScaleViewModel(ConverterViewModel parent, ITemperatureScale temperatureScale)
        {
            this.parent = parent;
            this.temperatureScale = temperatureScale;

-           this.parent.PropertyChanged += TemperatureUpdated;
+           this.parent.PropertyChanged += (sender, args) => PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(nameof(Temperature)));
        }

        public string Name => temperatureScale.Name;

        public double Temperature
        {
            get
            {
                return temperatureScale.ConvertFromKelvin(parent.TemperatureInKelvin);
            }
            set
            {
                parent.TemperatureInKelvin = temperatureScale.ConvertToKelvin(value);
            }
        }

        public event PropertyChangedEventHandler PropertyChanged;

-       private void TemperatureUpdated(object sender, PropertyChangedEventArgs args)
-       {
-           PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(nameof(Temperature)));
-       }
    }
```

This makes use of an "anonymous method" (also called a *lambda*): it is a method whose full definition is written exactly where it's needed.

* The `(sender, args)` part before the arrow represents the parameters. Types are automatically inferred for you by the compiler.
* The method's body comes after the arrow.
* The method is not given a name as it would be redundant. When you write `i *= 2`, you do not first name `2` either.

The advantage of this approach is that we don't pollute the class with unnecessary methods. If someone else needs to work on your code, they have one less method to bother with. Another potential advantage is that a lambda can capture local variables, but we do not make use of that capability in this situation. We will at a later time though.

Lastly, we need to update our bindings. The Celsius-related bindings become:

```diff
-   <Grid>
+   <Grid DataContext="{Binding Celsius}">
        <Grid.ColumnDefinitions>
            <ColumnDefinition />
        </Grid.ColumnDefinitions>
        <Grid.RowDefinitions>
            <RowDefinition />
            <RowDefinition />
        </Grid.RowDefinitions>
-       <TextBlock Grid.Row="0" Text="Celsius" Style="{StaticResource labelStyle}" />
+       <TextBlock Grid.Row="0" Text="{Binding Name}" Style="{StaticResource labelStyle}" />
        <TextBox Grid.Row="1"
                    Style="{StaticResource textBoxStyle}"
                    Text="{Binding
-                              Path=TemperatureInKelvin,
-                              Converter={StaticResource fahrenheitConverter},
+                              Path=Temperature,
                               UpdateSourceTrigger=PropertyChanged}" />
    </Grid>
```

Notice the following details:

* At the `MainWindow` level, the `DataContext` is `ConverterViewModel`.
* The `Grid`s `DataContext` chooses to set its own `DataContext` using `DataContext={Binding Celsius}`, which means "my `DataContext` should be equal to the `Celsius` property of my parent's `DataContext`. It is essentially "zooming in" on a specific part of the view model. Make sure you understand this bit, or ask for help.
* All controls within the grid have their `DataContext` set to a `TemperatureScaleViewModel` object. Since this object takes care of the conversion, we can get rid of the converter.

Snapshot: `temperature-scale-vm`

> ## Exercise
>
> Remove the `TemperatureConverter` class and resources.

Snapshot: `temperature-converter-rip`

## ItemsControl

Take a look at the scale-related controls in the XAML. The only way in which they differ is the `DataContext` they pick for themselves. This is great, because this allows us to finally decouple our XAML from the scales.

An `ItemsControl` is like a `foreach` loop for XAML. It takes a list of objects and a template. For each item in the list, it will instantiate this template. So, if we give it three `TemperatureScaleViewModel`s, we can ask it to create a `Grid` with a `TextBlock` and `TextBox` for each.

First, we need to have a list of `TemperatureScaleViewModel`s. Let's add it to the object that already has those objects, namely `ConverterViewModel`.

```diff
    public class ConverterViewModel : INotifyPropertyChanged
    {
        private double temperatureInKelvin;

        public event PropertyChangedEventHandler PropertyChanged;

        public ConverterViewModel()
        {
            this.Kelvin = new TemperatureScaleViewModel(this, new KelvinTemperatureScale());
            this.Celsius = new TemperatureScaleViewModel(this, new CelsiusTemperatureScale());
            this.Fahrenheit = new TemperatureScaleViewModel(this, new FahrenheitTemperatureScale());
        }

        public double TemperatureInKelvin
        {
            get
            {
                return temperatureInKelvin;
            }
            set
            {
                temperatureInKelvin = value;

                PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(nameof(TemperatureInKelvin)));
            }
        }

        public TemperatureScaleViewModel Kelvin { get; }

        public TemperatureScaleViewModel Celsius { get; }

        public TemperatureScaleViewModel Fahrenheit { get; }

+       public IEnumerable<TemperatureScaleViewModel> Scales
+       {
+           get
+           {
+               yield return Celsius;
+               yield return Fahrenheit;
+               yield return Kelvin;
+           }
+       }
    }
```

We could've implemented the getter of `Scales` as just returning a list, but we decided to do something fancier instead. Those interested can read [this page](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/yield).

Time to make use of `ItemsControl`:

```diff
    <StackPanel>
-       <Grid DataContext="{Binding Celsius}">
-           <Grid.ColumnDefinitions>
-               <ColumnDefinition />
-           </Grid.ColumnDefinitions>
-           <Grid.RowDefinitions>
-               <RowDefinition />
-               <RowDefinition />
-           </Grid.RowDefinitions>
-           <TextBlock Grid.Row="0" Text="{Binding Name}" Style="{StaticResource labelStyle}" />
-           <TextBox Grid.Row="1"
-                    Style="{StaticResource textBoxStyle}"
-                    Text="{Binding Path=Temperature, UpdateSourceTrigger=PropertyChanged}" />
-       </Grid>
-       <Grid DataContext="{Binding Fahrenheit}">
-           <Grid.ColumnDefinitions>
-               <ColumnDefinition />
-           </Grid.ColumnDefinitions>
-           <Grid.RowDefinitions>
-               <RowDefinition />
-               <RowDefinition />
-           </Grid.RowDefinitions>
-           <TextBlock Grid.Row="0" Text="{Binding Name}" Style="{StaticResource labelStyle}" />
-           <TextBox Grid.Row="1"
-                    Style="{StaticResource textBoxStyle}"
-                    Text="{Binding Path=Temperature, UpdateSourceTrigger=PropertyChanged}" />
-       </Grid>
-       <Grid  DataContext="{Binding Kelvin}">
-           <Grid.ColumnDefinitions>
-               <ColumnDefinition />
-           </Grid.ColumnDefinitions>
-           <Grid.RowDefinitions>
-               <RowDefinition />
-               <RowDefinition />
-           </Grid.RowDefinitions>
-           <TextBlock Grid.Row="0" Text="{Binding Name}" Style="{StaticResource labelStyle}" />
-           <TextBox Grid.Row="1"
-                    Text="{Binding Path=Temperature, UpdateSourceTrigger=PropertyChanged}"
-                    Style="{StaticResource textBoxStyle}" />
-       </Grid>
+       <ItemsControl ItemsSource="{Binding Scales}">
+           <ItemsControl.ItemTemplate>
+               <DataTemplate>
+                   <Grid>
+                       <Grid.ColumnDefinitions>
+                           <ColumnDefinition />
+                       </Grid.ColumnDefinitions>
+                       <Grid.RowDefinitions>
+                           <RowDefinition />
+                           <RowDefinition />
+                       </Grid.RowDefinitions>
+                       <TextBlock Grid.Row="0" Text="{Binding Name}" Style="{StaticResource labelStyle}" />
+                       <TextBox Grid.Row="1" Style="{StaticResource textBoxStyle}" Text="{Binding Path=Temperature, UpdateSourceTrigger=PropertyChanged}" />
+                   </Grid>
+               </DataTemplate>
+           </ItemsControl.ItemTemplate>
+       </ItemsControl>
        <Slider x:Name="slider" Value="{Binding Path=TemperatureInKelvin}" Minimum="0" Maximum="1000" />
    </StackPanel>
```

The `ItemsControl` takes each element in its `ItemsSource` and instantiates the controls specified in its `ItemTemplate`. Every instantiation needs to know to which item it corresponds; this information is conveyed through the use of the `DataContext` property.
In our specific case, given that there are three objects in `Scales`, the `ItemsControl` will produce three grids, each containing a `TextBlock` and a `TextBox`. The first `Grid` will receive a Celsius view model, the second a Fahrenheit view model and the third a Kelvin view model.
