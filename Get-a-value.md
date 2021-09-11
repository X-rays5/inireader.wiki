# Getting a value in the default section
```cpp
std::string val = inireader.GetDefault("beep");
```
# Getting a value in a section
```cpp
std::string val = inireader["beep"]["boop"]
```