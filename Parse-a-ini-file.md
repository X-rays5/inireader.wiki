Parsing a ini file is really easy
```cpp
try {
  inireader.Parse("test.ini", true);
} catch (std::runtime_error& e) {
  std::cerr << "[ERROR] " << e.what() << std::endl;
}
```