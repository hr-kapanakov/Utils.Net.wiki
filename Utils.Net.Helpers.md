## `ActiveDirectoryHelper`

Contains methods for work with Active Directory.
```csharp
public static class Utils.Net.Helpers.ActiveDirectoryHelper

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `GroupPrincipal` | GetGroup(`String` groupName) | Gets a certain group on Active Directory. | 
| `UserPrincipal` | GetUser(`String` userName) | Gets a certain user on Active Directory. | 
| `ArrayList` | GetUserAuthorizationGroups(`String` userName) | Gets a list of the users authorization groups. | 
| `ArrayList` | GetUserGroups(`String` userName) | Gets a list of the users group memberships. | 
| `Boolean` | IsAccountLocked(`String` userName) | Checks if user account is locked. | 
| `Boolean` | IsUserExisiting(`String` userName) | Checks if user exists on AD. | 
| `Boolean` | IsUserExpired(`String` userName) | Checks if the User Account is Expired. | 
| `Boolean` | IsUserGroupMember(`String` userName, `String` groupName) | Checks if user is a member of a given group. | 
| `Boolean` | ValidateCredentials(`String` userName, `String` password) | Validates the username and password of a given user. | 


## `RelativeFontSizeHelper`

Helper class which allow setting a relative FontSize.
```csharp
public class Utils.Net.Helpers.RelativeFontSizeHelper

```

Static Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `DependencyProperty` | RelativeFontSizeProperty | Identifies the attached RelativeFontSize dependency property. | 


Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Double` | GetRelativeFontSize(`DependencyObject` obj) | Get value of the `Utils.Net.Helpers.RelativeFontSizeHelper.RelativeFontSizeProperty` dependency property. | 
| `void` | SetRelativeFontSize(`DependencyObject` obj, `Double` value) | Set value to the `Utils.Net.Helpers.RelativeFontSizeHelper.RelativeFontSizeProperty` dependency property. | 


## `WPFHelper`

Provides a set of static methods for work with WPF objects.
```csharp
public static class Utils.Net.Helpers.WPFHelper

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | CheckAndInvoke(this `Dispatcher` dispatcher, `Action` callback) | Executes the specified `System.Action` synchronously on the thread the set `System.Windows.Threading.Dispatcher` is associated with. | 
| `T` | CheckAndInvoke(this `Dispatcher` dispatcher, `Func<T>` callback) | Executes the specified `System.Action` synchronously on the thread the set `System.Windows.Threading.Dispatcher` is associated with. | 
| `T` | FindVisualAncestor(this `DependencyObject` dependencyObject, `Func<T, Boolean>` condition = null) | Try to find first visual ancestor from the specified type of the `System.Windows.DependencyObject`. | 
| `T` | FindVisualDescendant(this `DependencyObject` dependencyObject, `Func<T, Boolean>` condition = null) | Try to find first visual descendant from the specified type of the `System.Windows.DependencyObject`. | 
| `void` | Format(this `TextBlock` textBlock, `String` text, `Boolean` clear = False) | Format text in `System.Windows.Controls.TextBlock` by adding it as inlines. | 
| `List<Popup>` | GetOpenPopups() | Gets all open `System.Windows.Controls.Primitives.Popup`s. | 
| `DependencyObject` | RecursiveContainerFromItem(this `ItemContainerGenerator` generator, `Object` item) | Recursively search for the `System.Windows.UIElement` container corresponding to the given item. | 
| `EventArgs<T>` | ToEventArgs(this `T` value) | Wrap specific data into `Utils.Net.Common.EventArgs`1`. | 


