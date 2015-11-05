

### Syntax ###
```cs
public class Bitmap
{
    // Properties
    public ulong Cluster;
    public bool InUse;

    // Static Methods
    public static Bitmap Get(string volume, ulong cluster)
    public static Bitmap GetByPath(string path, ulong cluster)
    public static Bitmap[] GetInstances(string volume)
    public static Bitmap[] GetInstancesByPath(string path)
}
```

### Properties ###
| Name  | Description |
| ------------- | ------------- |
| Cluster |  |
| InUse |  |

### Methods ###
| Name  | Description |
| ------------- | ------------- |
| Get(string, ulong) |  |
| GetByPath(string, ulong) |  |
| GetInstances(string) |  |
| GetInstancesByPath(string) |  |