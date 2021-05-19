# Get all sections
```cpp
std::vector<std::string> sections = inireader.GetSections(); // get all the names

std::map<std::string, std::map<std::string, std::string>> sections = inireader.GetSectionsRaw(); // get a copy of the map used by the library
```

# Get all keys
```cpp
std::vector<std::string> keys = inireader.GetKeys("beep"); // get all the names

std::map<std::string, std::string> keys = inireader.GetKeysRaw("beep") // get a copy of the map used by the library
```