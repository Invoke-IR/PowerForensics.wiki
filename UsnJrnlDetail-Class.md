

### Syntax ###
```cs
public class UsnJrnlDetail
{
    // Properties
    public ulong MaxSize;
    public ulong AllocationDelta;
    public ulong UsnId;
    public ulong LowestUsn;

    // Static Methods
    public static UsnJrnlDetail Get(string path)
    public static byte[] GetBytes(string path)
}
```

### Properties ###
| Name  | Description |
| ------------- | ------------- |
| MaxSize |  |
| AllocationDelta |  |
| UsnId |  |
| LowestUsn |  |

### Methods ###
| Name  | Description |
| ------------- | ------------- |
| Get(string) |  |
| GetBytes(string) |  |