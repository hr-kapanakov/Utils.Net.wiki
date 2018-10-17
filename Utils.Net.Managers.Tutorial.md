## `TutorialItem`

Class representing an item of tutorial.
```csharp
public class Utils.Net.Managers.Tutorial.TutorialItem
    : ITutorialItem

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Action<ITutorialItem>` | BeforeShow | Gets the action that should be executed before showing the item. | 
| `Nullable<Color>` | BorderColor | Gets the color of the `System.Windows.Controls.Border`. If null there will be no border. | 
| `PlacementMode` | PlacementMode | Gets the placement position of the `Utils.Net.Dialogs.TutorialDialog`. | 
| `String` | Text | Gets the text of the item. | 
| `String` | Title | Gets the title of the item. | 


