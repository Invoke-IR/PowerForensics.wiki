

### Syntax ###
```cs
public class GuidPartitionTable
{
    // Properties
    public readonly Version Revision;
    public readonly uint HeaderSize;
    public readonly ulong MyLBA;
    public readonly ulong AlternateLBA;
    public readonly ulong FirstUsableLBA;
    public readonly ulong LastUsableLBA;
    public readonly Guid DiskGuid;
    public readonly ulong PartitionEntryLBA;
    public readonly uint NumberOfPartitionEntries;
    public readonly uint SizeOfPartitionEntry;
    public readonly GuidPartitionTableEntry[] PartitionTable;

    // Static Methods
    public static byte[] GetBytes(string devicePath)
    public static GuidPartitionTable Get(string devicePath)

    // Instance Methods
    public GuidPartitionTableEntry[] GetPartitionTable()
}
```

### Properties ###
| Name  | Description |
| ------------- | ------------- |
| Revision |  |
| HeaderSize  |  |
| MyLBA |  |
| AlternateLBA | |
| FirstUsableLBA | |
| LastUsableLBA | |
| DiskGuid | |
| PartitionEntryLBA | |
| NumberOfPartitionEntries | |
| SizeOfPartitionEntry | |
| PartitionTable | |

### Methods ###
| Name  | Description |
| ------------- | ------------- |
| GetBytes(String) |  |
| Get(String)  |  |
| GetPartitionTable() |  |