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
