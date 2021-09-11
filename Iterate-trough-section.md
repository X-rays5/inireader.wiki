# Iterate trough section
```cpp
auto entries = inireader["beep"].entries;
    for (auto&& entry : entries ) {
        entry.first // key
        entry.second // value
    }
```