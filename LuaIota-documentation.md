## Header
Iotas are represented as tables produced by serializing Iotas using lua types.

Some iotas may be restricted from deserialization by config, or processed through a validator registered through an API.

## Automatically converted Lua types
- Number, boolean and nil primitives are converted between to and from number, boolean and null iotas.
- TODO: strings should be converted to appropriate iota implementation, if available.
- List iotas are converted to and from Lua tables with optinal 'n' field for lists containing null iotas.
  - If 'n' not present, mod attempts to reconstruct the table, accounting for holes between keys.
- Vector iotas are converted to and from [ComputerCraft vectors](https://tweaked.cc/module/vector.html) as tables only having x, y, z components.

## Iota deserialization restriction
All unknown iota types are restricted by default. This can be changed with `Allow Deserialization of Unknown Iota Types` setting.

Restricted iotas appear as Garbage in the stack.

To restrict malicious iotas, or allow trusted ones, include `data/hexcc/allow_iota_deserialization.json` file in your [datapack](https://minecraft.wiki/w/Data_pack) or addon's resources.

Example file contents:
```
{
  "hexal:gate": false,
  "hexal:item": false,
  "moreiotas:string": true
}
```
`<id>: false` explicitly disables deserialization for given type.

`<id>: true` explicitly allows deserialization for given type.

If you omit the namespace, `hexcasting` will be taken as default.
```
{
  "gate": false,
  "item": false,
  "string": true
}
```
will become
```
{
  "hexcasting:gate": false,
  "hexcasting:item": false,
  "hexcasting:string": true
}
```
which would not be correct for any addon iotas.

## Iota deserialization validators
If given iota type is allowed to deserize, it uses regular `IotaType.TYPED_CODEC` first, then pipes it through accociated iota validator.

Iota validator is simmilar to [`IotaType.validate(Iota, ServerLevel)`](https://github.com/FallingColors/HexMod/blob/a2e2b5fc7a8a78c080938d1a380bda0e3d174125/Common/src/main/java/at/petrak/hexcasting/api/casting/iota/IotaType.java#L62), but returns another iota instead as processing result.

To register one, use [`HexCCAPI.registerIotaDeserializationValidator`](https://github.com/alexyzer/HexCC/blob/f93f8a14bd474cc9707d675c989fc7c621d151a6/common/src/main/java/alexyzer/hexcc/HexCCAPI.java#L12).

##Built-in validators
- EntityIota containing player reference will turn into GarbageIota unless `Allow Deserialization of Player Iotas` setting is true.
- Contents of ListIota will be validated.
- PatternIota containing back-turns will turn into GarbageIota unless `Allow Deserialization of Invalid Pattern Iotas` setting is true.
- ContinuationIota's frames will be inspected and validated. ContinuationIota containing non-vanilla frames will turn into GarbageIota.
  - ContinuationIota validator extension is planned.