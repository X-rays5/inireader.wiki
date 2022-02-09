# Getting a value in the default section
```cpp
auto val = inireader.GetRootSection()["foo"].as<std::string>();
```
# Getting a value in a section
```cpp
auto val = inireader["foo"]["bar"].as<std::uint32_t>();
```