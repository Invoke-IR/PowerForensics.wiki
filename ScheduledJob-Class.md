

### Syntax ###
```cs
public class ScheduledJob
{
    public readonly PRODUCT_VERSION ProductVersion;
    public readonly ushort FileVersion;
    public readonly Guid UUID;
    private readonly ushort ApplicationNameOffset;
    private readonly ushort TriggerOffset;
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
    private readonly ushort ApplicationNameLength;
    public readonly string ApplicationName;
    private readonly ushort ParameterLength;
    public readonly string Parameters;
    private readonly ushort WorkingDirectoryLength;
    public readonly string WorkingDirectory;
    private readonly ushort AuthorLength;
    public readonly string Author;
    private readonly ushort CommentLength;
    public readonly string Comment;
    public readonly DateTime StartTime;
}
```

### Properties ###

### Methods ###