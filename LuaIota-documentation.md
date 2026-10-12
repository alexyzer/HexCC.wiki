Iotas are represented as tables produced by serializing Iotas using lua types.

Some compatible lua types are automatically converted to iotas as arguments:
- Numbers, booleans, null are converted to appropriate iotas.
- TODO: strings should be converted to appropriate iota implementation, if available.
- Lua lists (sequences) are converted to List Iotas, each element inside the list is parsed recursively.
- [ComputerCraft vectors](https://tweaked.cc/module/vector.html) are detected as tables only having x, y, z components and converted to vector iotas.

Some iotas may be restricted from deserialization by config, or processed through a validator registered through an API.