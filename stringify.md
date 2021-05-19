stringifying the whole ini file is done with one function call
```cpp
std::string stringified = inireader.Stringify(); // this also contains added sections and members to easily edit a file
```