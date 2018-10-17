## `CollectionExtensions`

Provides a set of static methods for querying objects that implement `System.Collections.ObjectModel.Collection`1`.
```csharp
public static class Utils.Net.Extensions.CollectionExtensions

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | AddRange(this `ICollection<T>` collection, `IEnumerable<T>` enumerable) | Adds the elements of the specified enumerable to the end of the `System.Collections.ObjectModel.Collection`1`. | 
| `void` | UpdateCollection(this `ICollection<T>` dist, `IEnumerable<T>` source) | Updates a specified `System.Collections.ObjectModel.Collection`1`. | 


## `EnumerableExtensions`

Provides a set of static methods for querying objects that implement `System.Collections.Generic.IEnumerable`1`.
```csharp
public static class Utils.Net.Extensions.EnumerableExtensions

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IEnumerable<T>` | Flatten(this `IEnumerable<T>` enumerable, `Func<T, IEnumerable<T>>` selector) | Flattens hierarchical structure of elements into one sequence. | 
| `void` | ForEach(this `IEnumerable<T>` enumerable, `Action<T>` action) | Performs the specified action on each element of the `System.Collections.Generic.IEnumerable`1`. | 
| `IEnumerable<T>` | Range(this `IEnumerable<T>` enumerable, `Int32` start, `Int32` count) | Returns a subset of the elements with set start index and count. | 
| `ObservableCollection<T>` | ToObservableCollection(this `IEnumerable<T>` enumerable) | Creates a `System.Collections.ObjectModel.ObservableCollection`1` from an `System.Collections.Generic.IEnumerable`1`. | 


