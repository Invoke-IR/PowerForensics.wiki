### Syntax ###
```cs
public class NetworkList
{
    // Properties
    public readonly DateTime WriteTime;
    public readonly string ProfileGuid;
    public readonly string Description;
    public readonly uint Source;
    public readonly string DnsSuffix;
    public readonly string FirstNetwork;
    public readonly PhysicalAddress DefaultGatewayMac;

    // Static Methods
    public static NetworkList[] GetInstances()
    public static NetworkList[] GetInstances(string hivePath)
}
```

### Properties ###
| Name  | Description |
| ------------- | ------------- |
| WriteTime |  |
| ProfileGuid |  |
| Description |  |
| Source |  |
| DnsSuffix |  |
| FirstNetwork |  |
| DefaultGatewayMac |  |

### Methods ###
| Name  | Description |
| ------------- | ------------- |
| GetInstances() |  |
| GetInstances(string) |  |