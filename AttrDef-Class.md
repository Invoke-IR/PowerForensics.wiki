

### Syntax ###
```cs
public class AttrDef
{
    // Properties
    public readonly string Name;
    public readonly uint Type;
    public readonly uint DisplayRule;
    public readonly string CollationRule;
    public readonly ATTR_DEF_ENTRY Flags;
    public readonly ulong MinSize;
    public readonly ulong MaxSize;

    // Static Methods
    public static AttrDef[] GetInstances(string volume)
    public static AttrDef[] GetInstancesByPath(string path)
}
```

### Properties ###
```
Name - 
Type - 
DisplayRule - 
CollationRule - 
Flags - 
MinSize - 
MaxSize - 
```

### Methods ###
| Name  | Description |
| ------------- | ------------- |
| GetInstances(string) |  |
| GetInstancesByPath(string) |  |