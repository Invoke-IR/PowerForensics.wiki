

### Syntax ###
```cs
public class ScheduledJob
{
    // Properties
    public readonly PRODUCT_VERSION ProductVersion;
    public readonly ushort FileVersion;
    public readonly Guid UUID;
    public readonly ushort ErrorRetryCount;
    public readonly ushort ErrorRetryInterval;
    public readonly ushort IdleDeadline;
    public readonly ushort IdleWait;
    public readonly uint MaximumRuntime;
    public readonly uint ExitCode;
    public readonly STATUS Status;
    public readonly TASK_FLAG Flags;
    public readonly DateTime RunTime;
    public readonly ushort RunningInstanceCount;
    public readonly string ApplicationName;
    public readonly string Parameters;
    public readonly string WorkingDirectory;
    public readonly string Author;
    public readonly string Comment;
    public readonly DateTime StartTime;

    // Static Methods
    public static ScheduledJob Get(string path)
    public static ScheduledJob[] GetInstances(string volume)

    // Override Methods
    public override string ToString()
}
```

### Properties ###
| Name  | Description |
| ------------- | ------------- |
|  |  |

### Methods ###
| Name  | Description |
| ------------- | ------------- |
|  |  |