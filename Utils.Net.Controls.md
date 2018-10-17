## `Button`

Extended `System.Windows.Controls.Button`.
```csharp
public class Utils.Net.Controls.Button
    : Button, IResource, IAnimatable, IInputElement, IFrameworkInputElement, ISupportInitialize, IHaveResources, IQueryAmbient, IAddChild, ICommandSource

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `CornerRadius` | CornerRadius | Gets or sets the corner radius of the `System.Windows.Controls.Border`. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | OnApplyTemplate() | Is called when a control template is applied. | 


Static Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `DependencyProperty` | CornerRadiusProperty | Identifies the `Utils.Net.Controls.Button.CornerRadius` dependency property. | 


## `ComboBox`

Extended `System.Windows.Controls.TextBox`.
```csharp
public class Utils.Net.Controls.ComboBox
    : ComboBox, IResource, IAnimatable, IInputElement, IFrameworkInputElement, ISupportInitialize, IHaveResources, IQueryAmbient, IAddChild, IGeneratorHost, IContainItemStorage

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `CornerRadius` | CornerRadius | Gets or sets the corner radius of the `Utils.Net.Controls.ComboBox`. | 
| `Func<Object, String, Boolean>` | Filter | Gets or sets function for items filtering. | 
| `String` | Hint | Gets or sets the hint text shown in the `Utils.Net.Controls.ComboBox.TextBox`. | 
| `ImageSource` | IconSource | Gets or sets the `System.Windows.Media.ImageSource` of the `Utils.Net.Controls.ComboBox.TextBox` icon. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | OnApplyTemplate() | Is called when a control template is applied. | 
| `void` | OnSelectionChanged(`SelectionChangedEventArgs` e) | Responds to a `Utils.Net.Controls.ComboBox` selection change by raising a  `System.Windows.Controls.Primitives.Selector.SelectionChanged` event. | 


Static Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `DependencyProperty` | CornerRadiusProperty | Identifies the `Utils.Net.Controls.ComboBox.CornerRadius` dependency property. | 
| `DependencyProperty` | FilterProperty | Identifies the `Utils.Net.Controls.ComboBox.Filter` dependency property. | 
| `DependencyProperty` | HintProperty | Identifies the `Utils.Net.Controls.ComboBox.Hint` dependency property. | 
| `DependencyProperty` | IconSourceProperty | Identifies the `Utils.Net.Controls.ComboBox.IconSource` dependency property. | 


## `Expander`

Extended `System.Windows.Controls.Expander`.
```csharp
public class Utils.Net.Controls.Expander
    : Expander, IResource, IAnimatable, IInputElement, IFrameworkInputElement, ISupportInitialize, IHaveResources, IQueryAmbient, IAddChild

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `ControlTemplate` | ToggleButtonTemplate | Gets or sets the corner radius of the `System.Windows.Controls.Border`. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | OnApplyTemplate() | Is called when a control template is applied. | 


Static Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `DependencyProperty` | ToggleButtonTemplateProperty | Identifies the `System.Windows.CornerRadius` dependency property. | 


## `NumericBox`

The control provides a `Utils.Net.Controls.TextBox` with button spinners that allow incrementing and decrementing  double values by using the spinner buttons, keyboard up/down arrows, or mouse wheel.
```csharp
public class Utils.Net.Controls.NumericBox
    : TextBox, IResource, IAnimatable, IInputElement, IFrameworkInputElement, ISupportInitialize, IHaveResources, IQueryAmbient, IAddChild, ITextBoxViewHost

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `CornerRadius` | CornerRadius | Gets or sets the corner radius of the `System.Windows.Controls.Border`. | 
| `Boolean` | IsValid | Gets a value indicating whether the `Utils.Net.Controls.NumericBox.Value` is a valid number. | 
| `Double` | Maximum | Gets or sets the maximum `Utils.Net.Controls.NumericBox.Value` allowed. | 
| `Double` | Minimum | Gets or sets the minimum `Utils.Net.Controls.NumericBox.Value` allowed. | 
| `Double` | Step | Gets or sets the increment/decrement step of the `Utils.Net.Controls.NumericBox.Value`. | 
| `String` | StringFormat | Gets or sets the string format used to convert `Utils.Net.Controls.NumericBox.Value` to `System.String`. | 
| `String` | Text | Gets the text contents of the text box. | 
| `Double` | Value | Gets or sets the current value shown in the `Utils.Net.Controls.NumericBox`. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | OnApplyTemplate() | Is called when a control template is applied. | 
| `void` | OnKeyUp(`KeyEventArgs` e) | Invoked whenever an unhandled System.Windows.Input.Keyboard.KeyUp attached routed  event reaches an element derived from this class in its route. Implement this  method to add class handling for this event. | 
| `void` | OnMouseWheel(`MouseWheelEventArgs` e) | Is called when a System.Windows.UIElement.MouseWheel event is routed to this  class (or to a class that inherits from this class). | 
| `void` | OnPropertyChanged(`DependencyPropertyChangedEventArgs` e) | Called when one or more of the dependency properties that exist on the element  have had their effective values changed. | 
| `void` | OnTextChanged(`TextChangedEventArgs` e) | Is called when content in this editing control changes. | 


Static Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `DependencyProperty` | CornerRadiusProperty | Identifies the `Utils.Net.Controls.NumericBox.CornerRadius` dependency property. | 
| `DependencyProperty` | IsValidProperty | Identifies the `Utils.Net.Controls.NumericBox.IsValid` dependency property. | 
| `DependencyProperty` | MaximumProperty | Identifies the `Utils.Net.Controls.NumericBox.Maximum` dependency property. | 
| `DependencyProperty` | MinimumProperty | Identifies the `Utils.Net.Controls.NumericBox.Minimum` dependency property. | 
| `DependencyProperty` | StepProperty | Identifies the `Utils.Net.Controls.NumericBox.Step` dependency property. | 
| `DependencyProperty` | StringFormatProperty | Identifies the `Utils.Net.Controls.NumericBox.StringFormat` dependency property. | 
| `DependencyProperty` | ValueProperty | Identifies the `Utils.Net.Controls.NumericBox.Value` dependency property. | 


## `TextBox`

Extended `System.Windows.Controls.TextBox`.
```csharp
public class Utils.Net.Controls.TextBox
    : TextBox, IResource, IAnimatable, IInputElement, IFrameworkInputElement, ISupportInitialize, IHaveResources, IQueryAmbient, IAddChild, ITextBoxViewHost

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `CornerRadius` | CornerRadius | Gets or sets the corner radius of the `System.Windows.Controls.Border`. | 
| `String` | Hint | Gets or sets the hint text shown in the `Utils.Net.Controls.TextBox`. | 
| `ImageSource` | IconSource | Gets or sets the `System.Windows.Media.ImageSource` of the icon. | 
| `Boolean` | ShowClearButton | Gets or sets a value indicating whether clean button should be shown. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | OnApplyTemplate() | Is called when a control template is applied. | 


Static Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `DependencyProperty` | CornerRadiusProperty | Identifies the `Utils.Net.Controls.TextBox.CornerRadius` dependency property. | 
| `DependencyProperty` | HintProperty | Identifies the `Utils.Net.Controls.TextBox.Hint` dependency property. | 
| `DependencyProperty` | IconSourceProperty | Identifies the `Utils.Net.Controls.TextBox.IconSource` dependency property. | 
| `DependencyProperty` | ShowClearButtonProperty | Identifies the `Utils.Net.Controls.TextBox.ShowClearButton` dependency property. | 


## `ToggleButton`

Extended `System.Windows.Controls.Primitives.ToggleButton`.
```csharp
public class Utils.Net.Controls.ToggleButton
    : ToggleButton, IResource, IAnimatable, IInputElement, IFrameworkInputElement, ISupportInitialize, IHaveResources, IQueryAmbient, IAddChild, ICommandSource

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `CornerRadius` | CornerRadius | Gets or sets the corner radius of the `System.Windows.Controls.Border`. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | OnApplyTemplate() | Is called when a control template is applied. | 


Static Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `DependencyProperty` | CornerRadiusProperty | Identifies the `Utils.Net.Controls.ToggleButton.CornerRadius` dependency property. | 


## `ToolTip`

Extended `System.Windows.Controls.ToolTip`.
```csharp
public class Utils.Net.Controls.ToolTip
    : ToolTip, IResource, IAnimatable, IInputElement, IFrameworkInputElement, ISupportInitialize, IHaveResources, IQueryAmbient, IAddChild

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Hotkey | Gets or sets the assigned hotkey. | 
| `ImageSource` | IconSource | Gets or sets the `System.Windows.Media.ImageSource` of the icon. | 
| `Double` | IconWidth | Gets or sets the width of the icon. | 
| `String` | Label | Gets or sets the label of the `Utils.Net.Controls.ToolTip`. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | OnApplyTemplate() | Is called when a control template is applied. | 


Static Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `DependencyProperty` | HotkeyProperty | Identifies the `Utils.Net.Controls.ToolTip.Hotkey` dependency property. | 
| `DependencyProperty` | IconSourceProperty | Identifies the `Utils.Net.Controls.ToolTip.IconSource` dependency property. | 
| `DependencyProperty` | IconWidthProperty | Identifies the `Utils.Net.Controls.ToolTip.IconWidth` dependency property. | 
| `DependencyProperty` | LabelProperty | Identifies the `Utils.Net.Controls.ToolTip.Label` dependency property. | 


## `VirtualizingWrapPanel`

Virtualize child elements `System.Windows.Controls.WrapPanel`.
```csharp
public class Utils.Net.Controls.VirtualizingWrapPanel
    : VirtualizingPanel, IResource, IAnimatable, IInputElement, IFrameworkInputElement, ISupportInitialize, IHaveResources, IQueryAmbient, IAddChild, IScrollInfo

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | CanHorizontallyScroll | Gets or sets a value indicating whether or not the horizontal axis can be scrolled. | 
| `Boolean` | CanVerticallyScroll | Gets or sets a value indicating whether or not the vertical axis can be scrolled. | 
| `Double` | ExtentHeight | Gets the vertical width of the extent. | 
| `Double` | ExtentWidth | Get the width of the extent. | 
| `Double` | HorizontalOffset | Gets the horizontal offset of the scrolled content. | 
| `Double` | ItemHeight | Gets or sets the height of all the items contained in VirtualizingWrapPanel. | 
| `Double` | ItemWidth | Gets or sets the width of all the items contained in VirtualizingWrapPanel. | 
| `Orientation` | Orientation | Gets or sets a value that specifies the direction in which child content is placed. | 
| `ScrollViewer` | ScrollOwner | Gets or sets the `System.Windows.Controls.ScrollViewer` element. | 
| `Double` | VerticalOffset | Gets the vertical offset of the scrolled content. | 
| `Double` | ViewportHeight | Get the vertical width of the viewport for this content. | 
| `Double` | ViewportWidth | Get the width of the viewport for this content. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Size` | ArrangeOverride(`Size` finalSize) | Place the child elements and determine the size of the panel. | 
| `void` | LineDown() | Scroll down the contents one logical unit at a time. | 
| `void` | LineLeft() | Scroll left within the content one logical unit at a time. | 
| `void` | LineRight() | Scroll right within the content one logical unit at a time. | 
| `void` | LineUp() | Scroll up the content one logical unit at a time. | 
| `Rect` | MakeVisible(`Visual` visual, `Rect` rectangle) | `System.Windows.Media.Visual` Until the coordinate space of the object is displayed,  forcibly scroll the content. | 
| `Size` | MeasureOverride(`Size` availableSize) | Measure the size of the layout required for the child element and determine the size of the panel. | 
| `void` | MouseWheelDown() | After the user clicks the mouse's wheel button, it scrolls down the contents. | 
| `void` | MouseWheelLeft() | Scroll left within the content after the user clicks the wheel button on the mouse. | 
| `void` | MouseWheelRight() | After the user clicks the mouse wheel button, scrolls right within the content. | 
| `void` | MouseWheelUp() | After the user clicks the mouse's wheel button, scroll up in the content. | 
| `void` | OnItemsChanged(`Object` sender, `ItemsChangedEventArgs` args) | This panel `System.Windows.Controls.ItemsControl` associated with  `System.Windows.Controls.ItemsControl.Items` when the collection is changed  callback to be called. | 
| `void` | PageDown() | Scroll down the contents one page at a time. | 
| `void` | PageLeft() | Scroll left within the content one page at a time. | 
| `void` | PageRight() | Scroll the contents one page to the right. | 
| `void` | PageUp() | Scroll up the contents one page at a time. | 
| `void` | SetHorizontalOffset(`Double` offset) | Set the horizontal offset value. | 
| `void` | SetVerticalOffset(`Double` offset) | Set the value of the vertical offset. | 


Static Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `DependencyProperty` | ItemHeightProperty | `Utils.Net.Controls.VirtualizingWrapPanel.ItemHeight` identifier of the dependency property. | 
| `DependencyProperty` | ItemWidthProperty | `Utils.Net.Controls.VirtualizingWrapPanel.ItemWidth` identifier of the dependency property. | 
| `DependencyProperty` | OrientationProperty | `Utils.Net.Controls.VirtualizingWrapPanel.Orientation` identifier of the dependency property. | 


