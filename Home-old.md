# Getting started

```
$ git clone https://github.com/UCLeuvenLimburg/vgo-temperature-converter.git temperature-converter
$ cd temperature-converter
$ git checkout empty-project
```

# Basics
Let's start by adding a textbox to the window. Open `MainWindow.xaml`
and make the following changes:
```diff
    <Window x:Class="TemperatureConverter.MainWindow"
            xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
            xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
            xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
            xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
            xmlns:local="clr-namespace:TemperatureConverter"
            mc:Ignorable="d"
            Title="MainWindow" Height="350" Width="525">
-       <Grid>
-               
-       </Grid>
+       <TextBox />
    </Window>
```

TODO Compare XAML/C# to HTML/JS.

Run the program (`CTRL+F5`). A window should appear containing a giant text box
in which you can type random text.

We now add a `TextBlock`. A `TextBlock` is a readonly piece of text and
can be used to display information on GUIs.

```diff
    <Window x:Class="TemperatureConverter.MainWindow"
            xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
            xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
            xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
            xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
            xmlns:local="clr-namespace:TemperatureConverter"
            mc:Ignorable="d"
            Title="MainWindow" Height="350" Width="525">
        <TextBox />
+       <TextBlock />
    </Window>
```

Visual Studio complains: 

```
The property 'Content' is set more than once.
```

The reason for this error messages is that a `Window` can contain
only a single child element. This may seem rather absurd:
how are we to build a decent GUI with such an extreme restriction?
But it actually makes perfect sense.

Let's assume a `Window` does indeed allow for multiple children.
Layout-wise, many questions arise:

* How should the child controls be positioned? Vertically? Horizontally?
* How should they be aligned? Should they be at the top. Should they instead be attached to the right side?
* What size should they be? Should they fill the window, or only use whatever room they actually need?

It would certainly have been possible for the authors of WPF to put this extra layout functionality in the `Window` class, but design-wise, that would have been a terrible idea. First, the `Window` class would need to contain a large amount of extra code. Secondly, all this code would need to be duplicated wherever the same layout logic is required.

Instead, WPF introduces *layout panels*. These are specials objects that take a number of child controls and position them according to certain rules. For example,

* `StackPanel` can be used to arrange controls either horizontally or vertically. For example, a typical listbox shows its items one below the other. In WPF, you would use a `StackPanel` to achieve that.
* `Grid` lets you position controls in a grid. This panel comes in handy when you want to align controls.
* `DockPanel` puts controls at the edges. For example, to place a toolbar at the top and a status bar at the bottom, you'd use a `DockPanel`.

Let's fix the above code.

```diff
    <Window x:Class="TemperatureConverter.MainWindow"
            xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
            xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
            xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
            xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
            xmlns:local="clr-namespace:TemperatureConverter"
            mc:Ignorable="d"
            Title="MainWindow" Height="350" Width="525">
+       <StackPanel>
            <TextBox />
            <TextBlock />
+       </StackPanel>
    </Window>
```

Both the `TextBox` and `TextBlock` are now placed inside a `StackPanel`.
Notice how the `Window` itself contains only one child, i.e., the `StackPanel`.

We can now compile the code without errors, but when running it.
* `TextBox` is smaller
* `TextBlock` invisible

```diff
    <Window x:Class="TemperatureConverter.MainWindow"
            xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
            xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
            xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
            xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
            xmlns:local="clr-namespace:TemperatureConverter"
            mc:Ignorable="d"
            Title="MainWindow" Height="350" Width="525">
+       <StackPanel>
            <TextBox />
            <TextBlock Text="Test" Background="Red" />
+       </StackPanel>
    </Window>
```


By default, a `StackPanel` will layout its children vertically. You can also ask it to arrange them horizontally instead:

```diff
    <Window x:Class="TemperatureConverter.MainWindow"
            xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
            xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
            xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
            xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
            xmlns:local="clr-namespace:TemperatureConverter"
            mc:Ignorable="d"
            Title="MainWindow" Height="350" Width="525">
-       <StackPanel>
+       <StackPanel Orientation="Horizontal">
            <TextBox />
            <TextBlock Text="Test" Background="Red" />
        </StackPanel>
    </Window>
```

The resulting layout is does not make particularly much sense.
Bring the world back to sanity by removing the `Orientation` property.
We'll look at other panels later.


```diff
    <Window x:Class="TemperatureConverter.MainWindow"
            xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
            xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
            xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
            xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
            xmlns:local="clr-namespace:TemperatureConverter"
            mc:Ignorable="d"
            Title="MainWindow" Height="350" Width="525">
-       <StackPanel Orientation="Horizontal">
+       <StackPanel>
            <TextBox />
            <TextBlock Text="Test" Background="Red" />
        </StackPanel>
    </Window>
```


# Adding a `Button` (add-button)
Let's add a `Button`.

```diff
    <Window x:Class="TemperatureConverter.MainWindow"
            xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
            xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
            xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
            xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
            xmlns:local="clr-namespace:TemperatureConverter"
            mc:Ignorable="d"
            Title="MainWindow" Height="350" Width="525">
        <StackPanel>
            <TextBox />
            <TextBlock Text="Test" Background="Red" />
+           <Button />
        </StackPanel>
    </Window>
```

If you run the program, you'll see that the `Button` contains no text. Since only people in sci-fi movies are able to understand such UIs, we better add a label.

```diff
    <Window x:Class="TemperatureConverter.MainWindow"
            xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
            xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
            xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
            xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
            xmlns:local="clr-namespace:TemperatureConverter"
            mc:Ignorable="d"
            Title="MainWindow" Height="350" Width="525">
        <StackPanel>
            <TextBox />
            <TextBlock Text="Test" Background="Red" />
-           <Button />
+           <Button Content="Convert!" />
        </StackPanel>
    </Window>
```

Reacting to button.

```diff
    <Window x:Class="TemperatureConverter.MainWindow"
            xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
            xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
            xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
            xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
            xmlns:local="clr-namespace:TemperatureConverter"
            mc:Ignorable="d"
            Title="MainWindow" Height="350" Width="525">
        <StackPanel>
            <TextBox />
            <TextBlock Text="Test" Background="Red" />
-           <Button Content="Convert!" />
+           <Button Content="Convert!" Click="Button_Click" />
        </StackPanel>
    </Window>
```

Notice `MainWindow.xaml.cs` change.

```diff
    public partial class MainWindow : Window
    {
        public MainWindow()
        {
            InitializeComponent();
        }

+       private void Button_Click(object sender, RoutedEventArgs e)
+       {

+       }
    }
```

`Button_Click` will be invoked when user clicks button.

```diff
    public partial class MainWindow : Window
    {
        public MainWindow()
        {
            InitializeComponent();
        }

        private void Button_Click(object sender, RoutedEventArgs e)
        {
+           MessageBox.Show(this, "You clicked the button");
        }
    }
```

`Button_Click` should perform the following steps:
* Read contents of `TextBox`
* Parse it
* Convert it from C to F
* Put result in `TextBlock`

We need to somehow refer to `TextBox` and `TextBlock`. Let's name them.

```diff
    <Window x:Class="TemperatureConverter.MainWindow"
            xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
            xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
            xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
            xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
            xmlns:local="clr-namespace:TemperatureConverter"
            mc:Ignorable="d"
            Title="MainWindow" Height="350" Width="525">
        <StackPanel>
-           <TextBox />
+           <TextBox x:Name="fahrenheitTextBox" />
-           <TextBlock Text="Test" Background="Red" />
+           <TextBlock x:Name="celsiusTextBlock" Text="Test" Background="Red" />
            <Button Content="Convert!" Click="Button_Click" />
        </StackPanel>
    </Window>
```


```diff
    public partial class MainWindow : Window
    {
        public MainWindow()
        {
            InitializeComponent();
        }

        private void Button_Click(object sender, RoutedEventArgs e)
        {
-           MessageBox.Show(this, "You clicked the button");
+           var fahrenheitString = fahrenheitTextBox.Text;
+           var fahrenheit = double.Parse(fahrenheitString);
+           var celsius = (fahrenheit - 32) / 1.8;
+           celsiusTextBlock.Text = celsius.ToString();
        }
    }
```

**Exercise** Add second button that resets to zero.
