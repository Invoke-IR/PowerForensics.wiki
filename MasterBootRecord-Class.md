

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
| MBRSignature  | Content Cell  |
| DiskSignature  | Content Cell  |
| BootCode |  |
| PartitionEntry |  |

### Methods ###
| Name  | Description |
| ------------- | ------------- |
| GetBytes(String)  | Content Cell  |
| Get(String)  | Content Cell  |
| GetPartitionTable() |  |