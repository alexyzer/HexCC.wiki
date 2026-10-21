___
# Casting spells

## [`cast`](https://github.com/alexyzer/HexCC/blob/f93f8a14bd474cc9707d675c989fc7c621d151a6/common/src/main/java/alexyzer/hexcc/computer/StaffPeripheral.java#L110)
- `cast()` : Execute Hermes's Gambit.
- `cast(iota)` : Execute given iota.
- `cast(angles[, startDir])` : Execute given pattern by signature with default startDir of `NORTH_EAST`.

___
# Stack manipultation

## [`pushStack`](https://github.com/alexyzer/HexCC/blob/f93f8a14bd474cc9707d675c989fc7c621d151a6/common/src/main/java/alexyzer/hexcc/computer/StaffPeripheral.java#L146)
- `pushStack(...)` : Push supplied iotas sequentially to top the stack.

## [`popStack`](https://github.com/alexyzer/HexCC/blob/f93f8a14bd474cc9707d675c989fc7c621d151a6/common/src/main/java/alexyzer/hexcc/computer/StaffPeripheral.java#L151)
- `popStack() -> iota` : Pop iota from the top of stack.

## [`getStack`](https://github.com/alexyzer/HexCC/blob/f93f8a14bd474cc9707d675c989fc7c621d151a6/common/src/main/java/alexyzer/hexcc/computer/StaffPeripheral.java#L159)
- `getStack() -> t` : Get the stack as a list of iotas.

## [`setStack`](https://github.com/alexyzer/HexCC/blob/f93f8a14bd474cc9707d675c989fc7c621d151a6/common/src/main/java/alexyzer/hexcc/computer/StaffPeripheral.java#L167)
- `setStack(t)` : Set the stack from a list of iotas.

## [`getRavenmind`](https://github.com/alexyzer/HexCC/blob/9457fc14d1dd87f2e3aeb826cf80703bfb172c5b/common/src/main/java/alexyzer/hexcc/computer/StaffPeripheral.java#L220)
- `getRavenmind() -> iota` : Get Iota held in Ravenmind

## [`seRavenmind`](https://github.com/alexyzer/HexCC/blob/9457fc14d1dd87f2e3aeb826cf80703bfb172c5b/common/src/main/java/alexyzer/hexcc/computer/StaffPeripheral.java#L227)
- `setRavenmind(iota)` : Set Iota held in Ravenmind


## [`clear`](https://github.com/alexyzer/HexCC/blob/f93f8a14bd474cc9707d675c989fc7c621d151a6/common/src/main/java/alexyzer/hexcc/computer/StaffPeripheral.java#L178)
- `clear()` : Clears the casting image, as you would shift-clicking with a staff.