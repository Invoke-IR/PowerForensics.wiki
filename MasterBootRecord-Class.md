

### Syntax ###
```cs
public class MasterBootRecord
{
    // Properties
    public readonly string MBRSignature;
    public readonly string DiskSignature;
    public readonly byte[] BootCode;
    public readonly PartitionEntry[] PartitionTable;

    // Static Methods
    public static byte[] GetBytes(string drivePath)
    public static MasterBootRecord Get(string drivePath)

    // Instance Methods
    public PartitionEntry[] GetPartitionTable()
}
```

### Properties ###
| Name  | Description |
| ------------- | ------------- |
| MBRSignature  |  |
| DiskSignature  |  |
| BootCode |  |
| PartitionEntry |  |

### Methods ###
| Name  | Description |
| ------------- | ------------- |
| GetBytes(String) |  |
| Get(String)  |  |
| GetPartitionTable() |  |