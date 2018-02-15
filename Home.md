# Disclaimer

This tutorial teaches you the basics of WPF. Many students have the bad habit of viewing this as an exercise they're supposed to make, a randomly imposed obstacle that keeps then from starting work on the actual project that will be graded.
As a consequence, they try to get through the instructions as quickly as they are able to without taking the time to *understand* what they're doing.

It is imperative that you see this exercise as a useful source of information. Take your time to actually *read* what you copy-pasted. Check that your interpretation is correct by experimenting: make small changes and verify that they do what you expected to. If they don't, don't ignore it but investigate or ask the lecturers about it. If you follow this advice, making the final project will be a *much* smoother experience.

1. [Setting up the git repository](git)
2. [First steps](first-steps)
3. [Layout](layout)
3. [Bindings](bindings)
3. [Layering](layering)

# Functionality

Create single TextBox.
Add Button "Convert Fahrenheit". Requires StackPanel.
Implement Button's Click event. Give TextBox name.

Exercise: Add second Button "Convert Celsius".
Exercise: Make second TextBox.

Adding labels.
Add SolidColorBrush background to labels.
Change to GradientBrush.
Set TextBox's alignment to Center.
Place Buttons to the right of the TextBoxes. Requires Grid, attached properties.

Exercise: Add Kelvin

Remove Buttons.
Add Slider. Handle ValueChanged event.

Introduce Bindings.
First only for Kelvin.
Then use ValueConverters for Celsius and Fahrenheit. Requires Resources.

# Design
Problems:
* Cannot edit text boxes
* Hardcoded scales
* Domain code stuck in WPF-specific class
* Duplicate code in V

Introduce ConverterViewModel with single field TemperatureInKelvin
Redirect bindings

Create ITemperatureScale.
Implement Kelvin, Celsius, Fahrenheit.

Create TemperatureScaleViewModel. Links to ConverterVM and ITemperatureScale. ConverterVM creates one for each scale.
Bind name and value. Use Mode=OneWay because no setter.
Notice name works, but value does respond to slider changes.
Time for observability.

# Observability
Expand ConverterVM.TemperatureInKelvin's getters and setters.
Add Update to TemperatureScaleVMs.
Have ConverterVM call Update in TemperatureInKelvin's setter.


# ItemsControl
