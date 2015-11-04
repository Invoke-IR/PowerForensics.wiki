

### Syntax ###
```cs
public class MasterBootRecord
{
    public readonly string MBRSignature;
    public readonly string DiskSignature;
    public readonly byte[] BootCode;
    public readonly PartitionEntry[] PartitionTable;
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