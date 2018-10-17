## `ProgressDialog`

Interaction logic for ProgressDialog.xaml
```csharp
public class Utils.Net.Dialogs.ProgressDialog
    : UserControl, IResource, IAnimatable, IInputElement, IFrameworkInputElement, ISupportInitialize, IHaveResources, IQueryAmbient, IAddChild, IDisposable, IComponentConnector

```

Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `Button` | CancelButton |  | 
| `TextBlock` | MessageTextBlock |  | 
| `ProgressBar` | ProgressBar |  | 
| `TextBlock` | SubMessageTextBlock |  | 


Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Double` | Current | Gets or sets the current position of the `System.Windows.Controls.ProgressBar`. | 
| `Double` | Maximum | Gets or sets the maximum position of the `System.Windows.Controls.ProgressBar`. | 
| `String` | Message | Gets or sets the message `System.String` of the `Utils.Net.Dialogs.ProgressDialog`. | 
| `String` | SubMessage | Gets or sets the sub-message `System.String` of the `Utils.Net.Dialogs.ProgressDialog`. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Delegate` | _CreateDelegate(`Type` delegateType, `String` handler) |  | 
| `void` | Dispose() | Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources. | 
| `void` | Dispose(`Boolean` disposing) | Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources. | 
| `void` | InitializeComponent() | InitializeComponent | 
| `void` | OnKeyDown(`KeyEventArgs` e) | Invoked when an unhandled `System.Windows.Input.Keyboard.KeyDownEvent` attached event  reaches an element in its route that is derived from this class. | 
| `Boolean` | UpdateProgress(`Double` current, `String` subMessage = null) | Updates the progress and data displayed in the dialog. | 
| `Boolean` | UpdateProgress(`Double` current, `Double` maximum, `String` subMessage = null) | Updates the progress and data displayed in the dialog. | 


Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `ProgressDialog` | Show(`String` caption, `Double` maximum, `String` message = ) | Start new `Utils.Net.Dialogs.ProgressDialog` window. | 
| `ProgressDialog` | Show(`Window` owner, `String` caption, `Double` maximum, `String` message = ) | Start new `Utils.Net.Dialogs.ProgressDialog` window. | 


## `SettingsDialog`

Interaction logic for SettingsDialog.xaml
```csharp
public class Utils.Net.Dialogs.SettingsDialog
    : UserControl, IResource, IAnimatable, IInputElement, IFrameworkInputElement, ISupportInitialize, IHaveResources, IQueryAmbient, IAddChild, IComponentConnector

```

Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `ContentPresenter` | content |  | 


Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Dictionary<String, ICommand>` | Commands | Gets the dictionary of all `System.Windows.Input.ICommand` that can be used. | 
| `Boolean` | ExpandableGroups | Gets or sets a value indicating whether the property groups will be expandable. | 
| `Boolean` | FixedSize | Gets or sets a value indicating whether the dialog will be with fixed size. | 
| `GetEditorDelegate` | GetEditorHandler | Gets or sets the `Utils.Net.Dialogs.SettingsDialog.GetEditorDelegate` handler. | 
| `Object` | Settings | Gets the object containing the settings. | 
| `Int32` | UpdateDelay | Gets or sets the amount of time, in milliseconds, to wait before updating the  binding source after the value on the target changes. | 
| `UpdateSourceTrigger` | UpdateSourceTrigger | Gets or sets a value that determines the timing of binding source updates. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Delegate` | _CreateDelegate(`Type` delegateType, `String` handler) |  | 
| `void` | InitializeComponent() | InitializeComponent | 
| `void` | OnKeyDown(`KeyEventArgs` e) | Invoked when an unhandled `System.Windows.Input.Keyboard.KeyDownEvent` attached event  reaches an element in its route that is derived from this class. | 


Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | Show(`String` caption, `Object` settings, `Dictionary<String, ICommand>` commands = null, `GetEditorDelegate` getEditorHandler = null) | Show `Utils.Net.Dialogs.SettingsDialog` window. | 
| `Boolean` | Show(`Window` owner, `String` caption, `Object` settings, `Dictionary<String, ICommand>` commands = null, `GetEditorDelegate` getEditorHandler = null) | Show `Utils.Net.Dialogs.SettingsDialog` window. | 


## `SimpleInputDialog`

Interaction logic for SimpleInputDialog.xaml
```csharp
public class Utils.Net.Dialogs.SimpleInputDialog
    : UserControl, IResource, IAnimatable, IInputElement, IFrameworkInputElement, ISupportInitialize, IHaveResources, IQueryAmbient, IAddChild, IComponentConnector

```

Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `TextBox` | InputTextBox |  | 
| `TextBlock` | MessageTextBlock |  | 


Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Input | Gets or sets the input of the user. | 
| `String` | Message | Gets or sets the message `System.String` for input. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Delegate` | _CreateDelegate(`Type` delegateType, `String` handler) |  | 
| `void` | InitializeComponent() | InitializeComponent | 
| `void` | OnKeyDown(`KeyEventArgs` e) | Invoked when an unhandled `System.Windows.Input.Keyboard.KeyDownEvent` attached event  reaches an element in its route that is derived from this class. | 


Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | GetText(`String` caption, `String` message = , `String` input = ) | Get `System.String` as user input by showing `Utils.Net.Dialogs.SimpleInputDialog` window. | 
| `String` | GetText(`Window` owner, `String` caption, `String` message = , `String` input = ) | Get `System.String` as user input by showing `Utils.Net.Dialogs.SimpleInputDialog` window. | 


## `TutorialDialog`

Interaction logic for TutorialDialog.xaml
```csharp
public class Utils.Net.Dialogs.TutorialDialog
    : UserControl, IResource, IAnimatable, IInputElement, IFrameworkInputElement, ISupportInitialize, IHaveResources, IQueryAmbient, IAddChild, IComponentConnector

```

Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `CheckBox` | CheckBox |  | 
| `Button` | CloseButton |  | 
| `Button` | NextButton |  | 
| `Button` | PreviousButton |  | 
| `TextBlock` | TextBlock |  | 
| `TextBlock` | TitleBlock |  | 


Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | IsCheckboxVisible | Gets or sets a value indicating whether the "Don't show again" checkbox will be visible. | 
| `Boolean` | IsCloseButtonVisible | Gets or sets a value indicating whether the close button should be visible. | 
| `TutorialManager` | Manager | Gets the manager of the tutorial. | 
| `String` | NextButtonText | Gets or sets the text of the next button. | 
| `String` | PreviousButtonText | Gets or sets the text of the previous button. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Delegate` | _CreateDelegate(`Type` delegateType, `String` handler) |  | 
| `void` | InitializeComponent() | InitializeComponent | 
| `void` | OnPreviewKeyDown(`KeyEventArgs` e) | Invoked when an unhandled `System.Windows.Input.Keyboard.PreviewKeyDownEvent` attached  event reaches an element in its route that is derived from this class. | 


Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Popup` | ShowBorder(`FrameworkElement` target, `Color` color, `Thickness` thickness) | Show border over the set target element with set color. | 
| `Popup` | ShowPopup(`TutorialManager` manager, `String` title, `String` text, `PlacementMode` placement, `UIElement` placementTarget, `String` previousButtonText = Previous, `String` nextButtonText = Next, `Boolean` isCloseButtonVisible = True, `Boolean` isCheckboxVisible = True) | Show `Utils.Net.Dialogs.TutorialDialog` popup. | 


