# Cells

> ## Disclaimer
>
> This part will have you write some advanced C# code. If you do not understand it fully, do not panic. Making the project won't require you to produce code of the same complexity.
>
> The purpose of this section is to show you that you have to be critical of your own code. When you identify weaknesses, you should try to think of ways to solidify your design. This generally means creating a separate class whose sole responsibility it is to "contain" the fragility, a bit like a quarantine. All subsequent code will then be able to *use* this vulnerable code, but not *be* vulnerable.
>
> For example, consider `T[]` versus `List<T>`. Algorithms are relatively complex pieces of code, i.e., have a higher chance of containing bugs, which makes it fragile code. Now, imagine `List<T>` is not provided by the standard library. You then have the choice:
>
> * Either you use `T[]` everywhere. Whenever you need to work with them, you repeat the same algorithms again and again. This makes your entire codebase fragile.
> * Or, you choose to introduce `List<T>`. This class contains all algorithmic complexity in one place, but the rest of code is much simpler, i.e., only a small part of your codebase is fragile.
>
> In practice, in our experience, the average student seems adamant to choose the first approach, without even considering the second. In this part we will try to convince you to be introspective, to ask yourself the question "Can a new class reduce the overall complexity of my code?"

The view gets its information from view model classes. However, as discussed earlier, the view has to know *when* this information changes, so as to update the GUI. While it would certainly be possible to have the view poll the view model at regular intervals, this would be very inefficient and battery unfriendly. Instead, we must let the view model give out signals about when it has changed. In other words, the view model needs to be *observable*.

Until now, we have implemented this observability using `INotifyPropertyChanged`. This interface contains a single event `PropertyChanged` to which the view can subscribe. It is then the view model's responsibility to call this event with the right argument (i.e., the name of the property that has changed). For example,

```cs
class SomeViewModel : INotifyPropertyChanged
{
    private int a;
    private string b;
    private bool c;

    public event PropertyChangedEventHandler PropertyChanged;

    public int A
    {
        get { return a; }
        set
        {
            a = value;
            PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(nameof(A)));
        }
    }

    public string B
    {
        get { return a; }
        set
        {
            b = value;
            PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(nameof(B)));
        }
    }

    public bool C
    {
        get { return c; }
        set
        {
            c = value;
            PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(nameof(C)));
        }
    }
}
```

As you can see, you need to add a call to `PropertyChanged` in each setter. Unfortunately, it is all too easy to forget one or to pass along the wrong property name. The compiler is no help: it does not know about observable properties, so it won't give you any warnings regarding forgotten `PropertyChanged` calls. Plus, the ensuing bugs will not be very noticeable. This is a very dangerous situation to find oneself in; it is therefore of the utmost importance that you think about how to deal with these problems.

If you're still not convinced and think you're quite capable of remembering to copy-paste a single line, consider the case of a color picker. A color can be described in multiple ways, among others:

* as a combination of red, green and blue
* as a combination of cyan, magenta, yellow and black
* as a combination of hue, saturation and brightness

We want to provide the user with a dialog box that allows him to make use of any three of these color spaces. Whenever the user changes a component, the components of the other two color spaces must be updated.

```cs
public class ColorPickerViewModel
{
    public double Red { ... }
    public double Green { ... }
    public double Blue { ... }

    public double Cyan { ... }
    public double Magenta { ... }
    public double Yellow { ... }
    public double Black { ... }

    public double Hue { ... }
    public double Saturation { ... }
    public double Brightness { ... }
}
```

Think about the implementation for these properties. A change in `Red` would cause `Cyan`, `Magenta`, `Yellow`, `Black`, `Hue`, `Saturation` and `Brightness` to be updated. You cannot let `Red`'s setter simply use the other properties' setters:

* You'd have infinite recursions.
* The observers need a consistent view. If `Red` were to update `Cyan` and `Cyan` would immediately notify observers, the latter would be confronted with an inconsistency, i.e., updated `Cyan` value, but `Magenta`, `Yellow`, `Black`, `Hue`, `Saturation` and `Brightness` would still have their old values.

Also consider the case where you get to update an existing class full of `PropertyChanged` calls. Prior to making any change to the codebase, you'd have to carefully find out which properties cause which other properties to change, lest you want to destroy the delicate structure.

What we need is a system where we can simply declare all dependencies between properties and let the machine sort out the nasty details.

## Cells

Conceptually, we need an "observable property", or more generally, an "observable variable". It should provide the following functionality:

* We should be able to read the observable variable's value.
* We should be able to overwrite the observable variable's value.
* The observable variable should provide a way to subscribe to "updates", i.e. we want to be notified each time the variable's value changes.

Why not build a class representing exactly this kind of variable? Let's call it a `Cell`, as that's a bit shorter than `ObservableVariable`.

Since the code we will be writing in this part will be completely independent of the rest of the application, we might as well put it in a separate project.

> ## Exercise
>
> * Create a new project named `Cells`.

Snapshot: `cell-project`.

Create a new file `Cell.cs` and add the following code to it:

```cs
public class Cell : INotifyPropertyChanged
{
    private object contents;

    public Cell(object initialContents = null)
    {
        this.contents = initialContents;
    }

    public object Value
    {
        get
        {
            return contents;
        }
        set
        {
            this.contents = value;

            PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(nameof(Value)));
        }
    }

    public event PropertyChangedEventHandler PropertyChanged;
}
```

The class has a single property `Value`. Whenever it is set, it fires a `PropertyChanged` event. Right now, the observable variable contains a value of type `object`. While this offers maximal flexibility (we can store any value we want in the `Cell`), it is not type safe. We turn turn `Cell` into a generic class `Cell<T>` as follows:

```diff
-   public class Cell : INotifyPropertyChanged
+   public class Cell<T> : INotifyPropertyChanged
    {
-       private object contents;
+       private T contents;

-       public Cell(object initialContents = null)
+       public Cell(T initialContents = default(T))
        {
            this.contents = initialContents;
        }

-       public object Value
+       public T Value
        {
            get
            {
                return contents;
            }
            set
            {
                this.contents = value;

                PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(nameof(Value)));
            }
        }

        public event PropertyChangedEventHandler PropertyChanged;
    }
```

Originally, the constructor's default parameter value was `null`. However, now that we changed the type from `object` to `T`, `null` is not necessarily a valid default parameter value. For example, if `T = bool`, `null` is not permitted. For such cases, C# introduced `default(T)` which will automatically choose the right default value for `T`: `0` for `int`, `false` for `bool`, etc.

Usage would look like this:
```cs
// Create an observable double
var x = new Cell<double>();

// Add an observer
x.PropertyChanged += (sender, args) => Debug.WriteLine("x has changed!");

// Increment x's value. Will also print "x has changed!"
x.Value++;
```

Let's put our newly defined `Cell<T>` to use.

> ## Exercise
>
> Update `ConverterViewModel` so that its `TemperatureInKelvin` is promoted from `double` to `Cell<double>`.
> `ConverterViewModel` should not implement `INotifyPropertyChanged` anymore.

As always, run the application to check your work.

Snapshot: `converter-vm-cell`.

## Synchronized Cells

`ConverterViewModel` is not the only place where we used `INotifyPropertyChanged`: there's still `TemperatureScaleViewModel`. However, we cannot simply use `Cell<T>` in this case as the `Temperature` property is more than just a simple observable variable: it's more of a "group" of observable variables whose values must remain in sync at all times:

* `ConverterViewModel.TemperatureInKelvin`
* `TemperatureScaleViewModel.Temperature` (in degrees Celsius)
* `TemperatureScaleViewModel.Temperature` (in degrees Fahrenheit)
* `TemperatureScaleViewModel.Temperature` (in Kelvin)

We can reduce the problem to just two variables:

* `TemperatureInKelvin`
* `TemperatureInCelsius`

If we find a solution to this problem, we can apply it on all variables in our view model classes.

Let's first think about how we want it to work conceptually and only bother with how to implement it in C# later. We would like two variables `kelvin` and `celsius` that are "magically" synchronized with each other:

```pseudo
// Warning: this is pseudocode!
// Define kelvin variable
var kelvin;

// Define celsius variable, state that it must at all times remain equal to kelvin-273.15
var celsius = { kelvin - 273.15 };

kelvin = 0;
// now celsius must be equal to -273.15

kelvin = 273.15;
// now celsius must be equal to 0

celsius = 100;
// now kelvin must be equal to 173.15
```

Both variables must also be observable:

```pseudo
// Pseudocode
kelvin.OnChanged += { print("kelvin has changed!") }
celsius.OnChanged += { print("celsius has changed!") }

kelvin = 122;
// must print
//   kelvin has changed!
//   celsius has changed!

celsius = 555;
// must print
//   kelvin has changed!
//   celsius has changed!
```

Now, how do we implement this in C#?

## Unidirectional

Let's first focus on making a unidirectional version. In the above example, we would be allowed to update kelvin (and celsius would change with it), but updating celsius would not be permitted:

```psuedo
var kelvin;
var celsius = { kelvin - 273.15 };

kelvin = 478;
// celsius == 204.85

celsius = 313; // Not supported (yet)
```

`kelvin` can be a regular `Cell<double>`. `celsius`, however, is a more complex beast. Let's determine what it needs to work:

* `celsius` needs to know what other value it depends upon. In our case, `celsius` depends on `kelvin`.
* `celsius` also needs to know how to transform `kelvin`'s value.

The second piece of information can be represented in C# using a lambda:

``` cs
// Create kelvin cell
var kelvin = new Cell<double>();

// Create celsius cell
var celsius = kelvin.Derive( k => k - 273.15 );
```

The lambda here is `k => k - 273.15`: a function that takes a value `k` and returns `k - 273.15`.
To implement it, add the following code to `Cell.cs`:

```diff
    public class Cell<T> : INotifyPropertyChanged
    {
        private T contents;

        public Cell(T initialContents = default(T))
        {
            this.contents = initialContents;
        }

-       public T Value
+       public virtual T Value
        {
            get
            {
                return contents;
            }
            set
            {
                this.contents = value;

                PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(nameof(Value)));
            }
        }

+       public Cell<U> Derive<U>(Func<T, U> transformer)
+       {
+           return new Derived<T, U>(this, transformer);
+       }

        public event PropertyChangedEventHandler PropertyChanged;
    }

+   public class Derived<IN, OUT> : Cell<OUT>
+   {
+       private readonly Cell<IN> dependency;

+       private readonly Func<IN, OUT> transformer;

+       public Derived(Cell<IN> dependency, Func<IN, OUT> transformer)
+           : base(transformer(dependency.Value))
+       {
+           this.dependency = dependency;
+           this.transformer = transformer;

+           this.dependency.PropertyChanged += (sender, args) => base.Value = transformer(dependency.Value);
+       }

+       public override OUT Value
+       {
+           get
+           {
+               return base.Value;
+           }
+           set
+           {
+               // Not implemented yet
+           }
+       }
+   }

```

Notice the following details:

* `Derived<IN, OUT>` is a subclass of `Cell<OUT>`.
* The `IN` type parameter is the type of the original cell's value (kelvin). The `OUT` type parameter is the type of the new cell (celsius). In our specific case, `IN = OUT = double`.
* We want to override the `Value` property. For this to be possible, C# requires you to declare it `virtual` is the base class. `virtual` basically means "people can override this member in subclasses."
* The initial contents of the `Derived` is specified by `: base(transformer(dependency.Value))`: it takes the value of the dependent cell (kelvin) and transforms it (`k - 273.15`).
* The `Derived` observes the dependent cell. Each time the dependent cell changes (i.e. `kelvin` is set to a new value), `base.Value = transformer(dependency.Value)` will be executed. In other words, the constructor's last line states "Each time my dependency's value changes, recompute my own value."

Let's now make use of `Derived`:

```diff
-   public class TemperatureScaleViewModel : INotifyPropertyChanged
+   public class TemperatureScaleViewModel
    {
        private readonly ConverterViewModel parent;

        private readonly ITemperatureScale temperatureScale;

        public TemperatureScaleViewModel(ConverterViewModel parent, ITemperatureScale temperatureScale)
        {
            this.parent = parent;
            this.temperatureScale = temperatureScale;

-           this.parent.TemperatureInKelvin.PropertyChanged += (sender, args) => PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(nameof(Temperature)));
+           this.Temperature = this.parent.TemperatureInKelvin.Derive(kelvin => temperatureScale.ConvertFromKelvin(kelvin));
        }

        public string Name => temperatureScale.Name;

-       public Cell<double> Temperature
-       {
-           get
-           {
-               return temperatureScale.ConvertFromKelvin(parent.TemperatureInKelvin.Value);
-           }
-           set
-           {
-               parent.TemperatureInKelvin.Value = temperatureScale.ConvertToKelvin(value);
-           }
-       }

-       public event PropertyChangedEventHandler PropertyChanged;
+       public Cell<double> Temperature { get; }
    }
```

Update the XAML:

```diff
<ItemsControl ItemsSource="{Binding Scales}">
        <ItemsControl.ItemTemplate>
            <DataTemplate>
                <Grid>
                    <Grid.ColumnDefinitions>
                        <ColumnDefinition />
                    </Grid.ColumnDefinitions>
                    <Grid.RowDefinitions>
                        <RowDefinition />
                        <RowDefinition />
                    </Grid.RowDefinitions>
                    <TextBlock Grid.Row="0" Text="{Binding Name}" Style="{StaticResource labelStyle}" />
                    <TextBox Grid.Row="1"
                             Style="{StaticResource textBoxStyle}"
                             Text="{Binding
-                                       Path=Temperature,
+                                       Path=Temperature.Value,
                                        UpdateSourceTrigger=PropertyChanged}" />
                </Grid>
            </DataTemplate>
        </ItemsControl.ItemTemplate>
    </ItemsControl>
```

Run the program. Moving the slider should behave correctly, but if you try to edit a text box, you'll notice that they stubbornly refuse to change. This is due to the fact that the setter has been left unimplemented in the `Derived` class. Let's fix this.

Snapshot: `derived-get`

## Bidirectional

Let's take on `Derived`'s setter. In order to be able to perform its job, it requires an "inverse transformer". In our case, this is a function that converts degrees Celsius back to Kelvin.

> ## Exercise
>
> Make `Derived`'s setter work.
>
> * You'll need an "untransformer" of type `Func<OUT, IN>`.
> * `Derived`'s setter should not modify its own value directly. Instead, it should set the `dependency`'s value to `untransformer(value)`. This in turn will cause the `Derived`'s value to change.

Snapshot: `derived-set`
