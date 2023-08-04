In many places, you will need to write the **FormID** of various forms (keyword, spell, projectile, etc). 

## FormID

This is **string** of form `Plugin.ext|0xformid`. For Skyrim.esm and DLCs you can also use regular **hex** numbers.

### Example

`"FenixProjs.esp|0x801"`

## FormIDs map

To make it easier to remember them, you can **associate** FormID with strings. This is done in the `"FormIDs"` map.\
As keys, you specify a string that is **convenient for you** (it must start with `key_`), and as values - **FormID**.

I suggest you to use this, because:
- You do not need to **google** fireball's FormID every time;
- **Write** your settings **faster** (VS Code offers hints with `Ctrl+Space` pressed);
- **Find** logical **errors** faster (e.g. set wrong kywd or catching cast of wrong projectile).

### Example

```json
"FormIDs": {
  "key_spellFireball": "Skyrim.esm|0x1C789"
}
```

Now you can use `key_spellFireball` everywhere instead of the **incomprehensible** FormID.
