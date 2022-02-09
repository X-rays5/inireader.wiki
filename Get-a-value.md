# Getting a value in the default section
```cpp
auto val = inireader.GetRootSection()["foo"].as<std::string>();
```
# Getting a value in a section
```cpp
auto val = inireader["foo"]["bar"].as<std::uint32_t>();
```
# Check if value is of right type
```cpp
bool is_uint = inireader["foo"]["bar"].is<std::uint32_t>();
```