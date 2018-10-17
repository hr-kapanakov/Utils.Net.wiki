## `CheckableItemViewModel`

Common ViewModel for a checkable item.
```csharp
public class Utils.Net.ViewModels.CheckableItemViewModel
    : ViewModelBase, INotifyPropertyChanged

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Nullable<Boolean>` | IsChecked | Gets or sets a value indicating whether the item is checked. | 
| `String` | Name | Gets or sets the name of the item. | 


Events

| Type | Name | Summary | 
| --- | --- | --- | 
| `EventHandler<EventArgs<Nullable<Boolean>>>` | IsCheckedChanged | Occurs when the `Utils.Net.ViewModels.CheckableItemViewModel.IsChecked` property get changed. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ToString() | Overrides the default ToString method. | 


## `CheckableItemViewModel<T>`

Common ViewModel for a checkable item with generic value.
```csharp
public class Utils.Net.ViewModels.CheckableItemViewModel<T>
    : CheckableItemViewModel, INotifyPropertyChanged

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `T` | Value | Gets or sets the generic value of the item. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ToString() | Overrides the default ToString method. | 


## `TreeItemViewModel`

Abstract ViewModel for a tree item.
```csharp
public abstract class Utils.Net.ViewModels.TreeItemViewModel
    : ViewModelBase, INotifyPropertyChanged

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `ObservableCollection<TreeItemViewModel>` | Children | Gets the `System.Collections.ObjectModel.ObservableCollection`1` of the children items. | 
| `Boolean` | IsExpanded | Gets or sets a value indicating whether the item is expanded. | 
| `TreeItemViewModel` | ParentItem | Gets parent item of the current. | 


Events

| Type | Name | Summary | 
| --- | --- | --- | 
| `EventHandler<EventArgs<Boolean>>` | IsExpandedChanged | Occurs when the `Utils.Net.ViewModels.TreeItemViewModel.IsExpanded` property get changed. | 


## `TreeItemViewModel<T>`

Common ViewModel for a tree item with generic content.
```csharp
public class Utils.Net.ViewModels.TreeItemViewModel<T>
    : TreeItemViewModel, INotifyPropertyChanged

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `T` | Content | Gets the content of the current item. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Propagate(`Action<TreeItemViewModel<T>>` action) | Execute `System.Action`1` and propagate it through the children. | 
| `String` | ToString() | Overrides the default ToString method. | 


## `ViewModelBase`

ViewModel base class, implements OnPropertyChanged.
```csharp
public abstract class Utils.Net.ViewModels.ViewModelBase
    : INotifyPropertyChanged

```

Events

| Type | Name | Summary | 
| --- | --- | --- | 
| `PropertyChangedEventHandler` | PropertyChanged | Property changed event handler. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | OnPropertyChanged(`String` propertyName = null) | Invokes property changed event for a specified changed property. | 
| `Boolean` | SetPropertyBackingField(`T&` backingField, `T` value, `String` propertyName = null) | Sets a non-automatic property backing field and invokes property changed event. | 


