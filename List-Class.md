

### Syntax ###
```cs
public class List
{
    // Properties
    public int Size;
    public string Signature;
    public bool Allocated;
    public ushort Count;
    public uint[] Offset;

    // Static Methods
    internal static List Factory(byte[] bytes, byte[] subKeyListBytes, string type)
}
```

### Properties ###

### Methods ###