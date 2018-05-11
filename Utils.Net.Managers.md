## `DBConnectionManager`

Provides functionality for work with common data providers.
```csharp
public class Utils.Net.Managers.DBConnectionManager
    : IDBConnectionManager

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | IsConnected | Gets a value indicating whether the connection is open. | 
| `Int32` | ReadTimeout | Gets or sets the wait time in seconds before terminating the attempt to execute a read command and generating an error.  Default value is 30 seconds. | 
| `Int32` | WriteTimeout | Gets or sets the wait time in seconds before terminating the attempt to execute a write command and generating an error.  Default value is 60 seconds. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Connect() | Establishes new connection. | 
| `void` | Disconnect() | Terminates current connection. | 
| `void` | ExecuteParameterizedWrite(`DbCommand` parameterizedCommand) | Execute parameterized non query with given parameterized command. | 
| `DbDataReader` | ExecuteRead(`String` sqlStatement) | Executes a sql query with the given statement. | 
| `void` | ExecuteWrite(`String` sqlStatement) | Executes non query with the given statement. | 


## `MailManager`

Provides mail sending functionality.
```csharp
public class Utils.Net.Managers.MailManager
    : IMailManager

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | SuspendMailing | Gets or sets a value indicating whether mailing is suspended. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | SendMail(`List<String>` recipients, `String` subject, `String` content) | Sends mail to specified recipients. | 
| `void` | SendMail(`List<String>` recipients, `List<String>` ccRecipients, `String` subject, `String` content) | Sends mail to specified recipients. | 
| `Task` | SendMailAsync(`List<String>` recipients, `String` subject, `String` content) | Sends async mail to specified recipients. | 
| `Task` | SendMailAsync(`List<String>` recipients, `List<String>` ccRecipients, `String` subject, `String` content) | Sends async mail to specified recipients. | 


## `NavigationManager`

Provides functionality to navigate between different `System.Windows.Controls.Control`.
```csharp
public class Utils.Net.Managers.NavigationManager
    : ViewModelBase, INotifyPropertyChanged, INavigationManager

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | BackwardStackCapacity | Gets or sets the capacity of the backward stack before reducing it.  Default value is 10. | 
| `Int32` | BackwardStackReductionCount | Gets or sets the count of the elements to be reduced when backward stack capacity get reached.  Default value is 5. | 
| `Boolean` | CanNavigateBackward | Gets a value indicating whether it's possible to navigate backward. | 
| `Boolean` | CanNavigateForward | Gets a value indicating whether it's possible to navigate forward. | 
| `Control` | CurrentControl | Gets the currently selected `System.Windows.Controls.Control`. | 


Events

| Type | Name | Summary | 
| --- | --- | --- | 
| `EventHandler<EventArgs<Control>>` | CurrentControlChanged | Event trigger if the a navigation command has been called. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | NavigateBackward(`Boolean` clearForwardStack = False) | Navigates backward to the top element of the backward stack. | 
| `Boolean` | NavigateForward() | Navigates forward to the top element of the forward stack. | 
| `Boolean` | NavigateTo(`Control` control, `Boolean` clearForwardStack = True) | Navigates to specified control and sets is as `Utils.Net.Managers.NavigationManager.CurrentControl`. | 


