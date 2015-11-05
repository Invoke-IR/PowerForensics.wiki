

### Syntax ###
```cs
public class NonResident : Attr
{
    // Properties
    public readonly ulong AllocatedSize;
    public readonly ulong RealSize;
    public readonly ulong InitializedSize;
    public readonly DataRun[] DataRun;

    // Instance Methods
    public byte[] GetBytes(string volume)
    public byte[] GetSlack(string volume)
}
```

### Properties ###
| Name  | Description |
| ------------- | ------------- |
| AllocatedSize |  |
| RealSize |  |
| InitializedSize |  |
| DataRun |  |

### Methods ###
| Name  | Description |
| ------------- | ------------- |
| GetBytes(string) |  |
| GetSlack(string) |  |