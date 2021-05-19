# Setting values
```cpp
// This will add a key and value to the given section
inireader.SetValue("beep", "boop", "ai"); // does the excact same as inireader.AddKv
```
# Adding values
```cpp
// this will add a section named beep
inireader.AddSection("beep"); // this is also automatically done when setting a value when the section doesn't exist

// This will add a key and value to the given section
inireader.AddKv("beep", "boop", "ai"); // does the excact same as inireader.SetValue
```
# Removing values
```cpp
// This will remove the given section and all of it's data
inireader.RemoveSection("beep");

// This will remove the kv from the given section
inireader.RemoveKv("beep", "boop");
```