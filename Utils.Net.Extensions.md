## `CollectionExtensions`

Provides a set of static methods for querying objects that implement `System.Collections.ObjectModel.Collection`1`.
```csharp
public static class Utils.Net.Extensions.CollectionExtensions

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | AddRange(this `ICollection<T>` collection, `IEnumerable<T>` enumerable) |  | 
| `void` | UpdateCollection(this `ICollection<T>` dist, `IEnumerable<T>` source) |  | 


## `EnumerableExtensions`

Provides a set of static methods for querying objects that implement `System.Collections.Generic.IEnumerable`1`.
```csharp
public static class Utils.Net.Extensions.EnumerableExtensions

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IEnumerable<T>` | Flatten(this `IEnumerable<T>` enumerable, `Func<T, IEnumerable<T>>` selector) |  | 
| `void` | ForEach(this `IEnumerable<T>` enumerable, `Action<T>` action) |  | 
| `IEnumerable<T>` | Range(this `IEnumerable<T>` enumerable, `Int32` start, `Int32` count) |  | 
| `ObservableCollection<T>` | ToObservableCollection(this `IEnumerable<T>` enumerable) |  | 


