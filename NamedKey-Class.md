

### Syntax ###
```cs
public class NamedKey : Cell
{
    // Properties
    public readonly string HivePath;
    public readonly DateTime WriteTime;
    public readonly uint NumberOfSubKeys;
    public readonly uint NumberOfVolatileSubKeys;
    public readonly uint NumberOfValues;
    public readonly string FullName;
    public readonly string Name;

    // Static Methods
    public static NamedKey[] GetInstances(string path, string key)
    public static NamedKey[] GetInstancesRecurse(string path)
    
    // Instance Methods
    public ValueKey[] GetValues()
    public NamedKey[] GetSubKeys()
    public SecurityDescriptor GetSecurityKey()
}
```

### Properties ###
| Name  | Description |
| ------------- | ------------- |
| HivePath |  |
| WriteTime |  |
| NumberOfSubKeys |  |
| NumberOfVolatileSubKeys |  |
| NumberOfValues |  |
| FullName |  |
| Name |  |

### Methods ###
| Name  | Description |
| ------------- | ------------- |
| GetInstances(string, string) |  |
| GetInstancesRecurse(string) |  |
| GetValues() |  |
| GetSubKeys() |  |
| GetSecurityKey() |  |