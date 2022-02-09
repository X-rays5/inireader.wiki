# Iterate over section
```cpp
for (auto&& section : test_ctx.ini_file) {
  std::cout << section.first << " has " << section.second.Size() << " keys\n";
}
std::cout << std::endl;
```
# Iterate over keys
```cpp
// root section
for (auto&& member : test_ctx.ini_file.GetRootSection()) {
  std::cout << member.first << " is a float: " << member.second.is<float>() << '\n';
}
std::cout << std::endl;

// member section
for (auto&& member : test_ctx.ini_file["Numbers"]) {
   std::cout << member.first << " is a float: " << member.second.is<float>() << '\n';
}
std::cout << std::endl;
```