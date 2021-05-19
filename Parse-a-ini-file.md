Parsing a ini file is really easy
```cpp
inireader.Parse("test.ini");
if (!inireader.HasParseError()) {
    // any code in here you want
} else {
    std::cout << "[ERROR] " << inireader.GetParseError() << "\n";
}
```