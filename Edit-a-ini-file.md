# Adding values
```cpp
// This will add a key and value to the given section
inireader.AddKv("beep", "boop", "ai");

// This will add a key and value to the default section
inireader.AddKVDefault("oh", "yes");
```
# Removing values
```cpp
// This will remove the given section and all of it's data
inireader.RemoveSection("beep");

// This will remove the kv from the given section
inireader.RemoveKV("beep", "boop");

// This will remove the given key from the default section
inireader.RemoveKVDefault("boop");

// This will remove everything from the default section
inireader.RemoveDefault()
```