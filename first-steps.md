# First Steps

If you haven't yet, open the solution (`.sln`) in the repository. A solution consists of multiple projects that belong together. You can compare it to Eclipse's workspace. In our case, our solution is named `TemperatureConverter` and has only one project, named `View`. Why we choose this odd name will become clear later.

Let's first take a quick peek into the future, to get an idea what we will be implementing. Execute the following command in the Git Bash shell:

```bash
$ git checkout post-convert-to-celsius
```

Visual Studio should notice that files have changed. If asked, tell it to reload all files. Run the project (`CTRL+F5`). A text box and a button should appear. Enter a numeric value in the text box, e.g. 0. Press the button to convert it from &deg;F to &deg;C.

Now, go back to your own branch:

```
$ git checkout student
```

Let's implement this step by step. In Visual Studio, look for the Solution Explorer. Generally it is placed at the right border of the main window. If you can't find it, you can open it using the View menu.

The Solution Explorer shows you which projects populate your solution and which files comprise your project. For now, we are only interested in `MainWindow.xaml` and `MainWindow.xaml.cs` (you might have to press the uncollapse arrow to see that one.) Open `MainWindow.xaml` and you'll notice it looks like XML/HTML, whereas `MainWindow.xaml.cs` is plain C# code. These two files are intimately linked to each other, as you'll see later. `.xaml` and `.cs` correspond more or less to `.html` and `.js` files: the first describes the layout, the second focuses on behavior.

We now add a `TextBox`. In `MainWindow.xaml`, perform the following changes:

```diff
    <Window x:Class="View.MainWindow"
            xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
            xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
            xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
            xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
            xmlns:local="clr-namespace:View"
            mc:Ignorable="d"
            Title="MainWindow" Height="350" Width="525">
-       <Grid>

-       </Grid>
+       <TextBox />
    </Window>
```

If you run your project (`CTRL+F5`), a window with a text box in it should appear. The text box might not be clearly visible since it fills the entire window.

Next, add a button:

```diff
    <Window x:Class="View.MainWindow"
            xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
            xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
            xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
            xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
            xmlns:local="clr-namespace:View"
            mc:Ignorable="d"
            Title="MainWindow" Height="350" Width="525">
        <TextBox />
+       <Button />
    </Window>
```

Visual Studio will complain:

> The property "Content" can only be set once.

Apparently, a `Window` is allowed to contain only a single child control.
This may seem rather absurd: how are we to build a decent GUI with such an extreme restriction?
But it actually makes perfect sense from a software engineering point of view.

Let's assume a `Window` does indeed allow for multiple children. Layout-wise, many questions arise:

* How should the child controls be arranged? Vertically? Horizontally?
* How should they be aligned? Should they be at the top? Or should they instead be docked to the right side?
* What size should they be? Should they fill the window, or only use whatever room they actually need?

It would certainly have been possible for the authors of WPF to put this extra layout functionality in the `Window` class, but design-wise, that would have been a terrible idea. First, the `Window` class would need to contain a large amount of extra code. Secondly, all this code would need to be duplicated wherever the same layout functionality is required.

Instead, WPF introduces *layout panels*. These are special objects that take a number of child controls and position them according to certain rules. For example,

* `StackPanel` can be used to arrange controls either horizontally or vertically. For example, a typical listbox shows its items one below the other. In WPF, we would use a `StackPanel` to achieve that.
* `Grid` lets you position controls in a grid. This panel comes in handy when you want to align controls.
* `DockPanel` puts controls at the edges. For example, to place a toolbar at the top and a status bar at the bottom, you'd use a `DockPanel`.

So, let's make Visual Studio happy by adding a layout panel:

```diff
    <Window x:Class="View.MainWindow"
            xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
            xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
            xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
            xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
            xmlns:local="clr-namespace:View"
            mc:Ignorable="d"
            Title="MainWindow" Height="350" Width="525">
+       <StackPanel>
            <TextBox />
            <Button />
+       </StackPanel>
    </Window>
```

Notice how `Window` now has a single child, i.e., the `StackPanel`, which in turn contains both our controls.

Run it again: the `TextBox` does not occupy the entire Window's client area anymore and the `Button` is placed directly below it. However, the poor `Button` seems a bit squashed, which is due to the fact that we failed to give it a proper label. Let's remedy this oversight now.

```diff
    <Window x:Class="View.MainWindow"
            xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
            xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
            xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
            xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
            xmlns:local="clr-namespace:View"
            mc:Ignorable="d"
            Title="MainWindow" Height="350" Width="525">
        <StackPanel>
            <TextBox />
-           <Button />
+           <Button Content="Convert to Celsius" />
        </StackPanel>
    </Window>
```

Run it again<sup name="g1">[1](#f1)</sup> and you should get a less awkward result. Click the button, of course, does nothing. Let's change that.

Whenever the user clicks the button, we want the contents of the text box to be converted from degrees Fahrenheit to degrees Celsius. We can achieve this by asking the button to execute a piece of code whenever the user clicks on it. This is achieved using the `Click` event:

```diff
    <Window x:Class="View.MainWindow"
            xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
            xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
            xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
            xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
            xmlns:local="clr-namespace:View"
            mc:Ignorable="d"
            Title="MainWindow" Height="350" Width="525">
        <StackPanel>
            <TextBox />
-           <Button Content="Convert to Celsius" />
+           <Button Content="Convert to Celsius" Click="ConvertToCelsius" />
        </StackPanel>
    </Window>
```

Put the cursor on `ConvertToCelsius` and press `F12`. This will do the following:
* A method `ConvertToCelsius` with the right signature will be generated for you in `MainWindow.xaml.cs`.
* The view will switch to `MainWindow.xaml.cs`.

```diff
    namespace View
    {
        /// <summary>
        /// Interaction logic for MainWindow.xaml
        /// </summary>
        public partial class MainWindow : Window
        {
            public MainWindow()
            {
                InitializeComponent();
            }

+           private void ConvertToCelsius(object sender, RoutedEventArgs e)
+           {

+           }
        }
    }
```

No magic is involved: you could have as well written the code for `ConvertToCelsius` yourself, it would have made no difference.

Code written in `ConvertToCelsius` will be executed each time the user presses the button. Let's first add some dummy code:

```diff
    namespace View
    {
        /// <summary>
        /// Interaction logic for MainWindow.xaml
        /// </summary>
        public partial class MainWindow : Window
        {
            public MainWindow()
            {
                InitializeComponent();
            }

            private void ConvertToCelsius(object sender, RoutedEventArgs e)
            {
+               MessageBox.Show(this, "You clicked the button", "Clicked!");
            }
        }
    }
```

Run the program and click the button. Check that a message box is indeed shown.

We can now implement our intended behavior: when the user clicks the button, the contents of the text box should be converted to degrees Celsius. E.g., if the user entered `100`, a button click should turn that 100&deg;F into 37,78&deg;C. These are the necessary steps:

1. Fetch the user's input from the text box.
2. This is a string. We need a double. Parse it.
3. Apply the mathematical formula that converts &deg;F to &deg;C.
4. Convert the result back into a string.
5. Let the text box show this string.

In order to implement step 1, we need a way to refer to the text box. Let's give it a name:

```diff
    <Window x:Class="View.MainWindow"
            xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
            xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
            xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
            xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
            xmlns:local="clr-namespace:View"
            mc:Ignorable="d"
            Title="MainWindow" Height="350" Width="525">
        <StackPanel>
-           <TextBox />
+           <TextBox x:Name="textBox" />
            <Button Content="Convert to Celsius" Click="ConvertToCelsius" />
        </StackPanel>
    </Window>
```

Adding the `x:Name="textBox"` lets WPF generate a variable named `textBox` that contains a reference to the `TextBox` object. Let's check this:

```diff
    namespace View
    {
        /// <summary>
        /// Interaction logic for MainWindow.xaml
        /// </summary>
        public partial class MainWindow : Window
        {
            public MainWindow()
            {
                InitializeComponent();
            }

            private void ConvertToCelsius(object sender, RoutedEventArgs e)
            {
-               MessageBox.Show(this, "You clicked the button", "Clicked!");
+               textBox.Text = "You clicked the button";
            }
        }
    }
```

Run the project.

Now's a good time to save your work, i.e. make a snapshot of your own. First tell git that you wish to keep track of everything you changed:

```
$ git add .
```

Next, tell git to take a snapshot, or as git calls them, a commit:

```
$ git commit -m 'my first snapshot'
```

`my first snapshot` is the message associated with the commit. Feel free to change it.

We too have taken a snapshot at this point of the development of the project. We tagged it `pre-convert-to-celsius` (note that this is not the same as a commit message - you yourself did not tag your commit.) You can switch to our snapshot to compare your code:

```
$ git checkout pre-convert-to-celsius
```

Don't forget to switch back to your own branch:

```
$ git checkout student
```


> ## Exercise
>
> Implement the 5 steps described above.
>
> Hint: parsing is done using `var val = double.Parse(str)`. Look for the conversion formula online.

Run your program and check that 100&deg;F does indeed gets converted into 37.78&deg;C.

We have taken a new snapshot at this point. If you're stuck, you can take a look at our solution. Our snapshot is tagged `post-convert-to-celsius`.

> ## Exercise
>
> Add a second `Button` that does the opposite of the first, i.e. it converts the text box's contents from &deg;C to &deg;F.

Snapshot tag: `second-conversion-button`

> ## Exercise
>
> Add a second `TextBox`. The first text box is meant for temperatures expressed in degrees Celsius, the second text box for Fahrenheit. The `Convert To Celsius` button should read the value in the Fahrenheit text box and write its conversion to &deg;C to the Celsius text box and vice versa.

Snapshot tag: `second-textbox`

<b name="f1">1</b> Obsessively checking your work all the time (e.g. by launching your application or running the tests) is highly recommended. Too many students spend their time writing dozen lines of code only to find out that something somewhere does not work as intended and they have to lose time tracking down the bug(s). If, however, you force yourself to check your work after every little change, finding the culprit will be trivial.[↩](#g1)