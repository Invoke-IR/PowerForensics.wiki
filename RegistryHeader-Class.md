

### Syntax ###
```cs
public class RegistryHeader
{
    // Properties
    public readonly string Signature;
    public readonly uint PrimarySequenceNumber;
    public readonly uint SecondarySequenceNumber;
    public readonly DateTime ModificationTime;
    public readonly Version Version;
    public readonly string FileType;
    public readonly uint RootKeyOffset;
    public readonly uint HiveBinsDataSize;
    public readonly uint Checksum;

    // Static Methods
    public static byte[] GetBytes(string path)
    public static RegistryHeader Get(string path)
}
```

### Properties ###
| Name  | Description |
| ------------- | ------------- |
| Signature |  |
| PrimarySequenceNumber |  |
| SecondarySequenceNumber |  |
| ModificationTime |  |
| Version |  |
| FileType |  |
| RootKeyOffset |  |
| HiveBinDataSize |  |
| Checksum |  |

### Methods ###
| Name  | Description |
| ------------- | ------------- |
| GetBytes(string) |  |
| Get(string) |  |