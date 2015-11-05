

### Syntax ###
```cs
public class Timezone
{
    // Properties
    public readonly string RegistryTimezone;
    public readonly string dotNetStandardTimezone;
    public readonly string dotNetDaylightTimezone;
    public readonly bool IsDaylightSavingTime;

    // Static Methods
    public static Timezone Get()
    public static Timezone Get(string hivePath)
}
```

### Properties ###
| Name  | Description |
| ------------- | ------------- |
| RegistryTimezone |  |
| dotNetStandardTimezone |  |
| dotNetDaylightTimezone |  |
| IsDaylightSavingsTime |  |

### Methods ###
| Name  | Description |
| ------------- | ------------- |
| Get() |  |
| Get(string) |  |