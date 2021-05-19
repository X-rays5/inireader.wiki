Getting a value is easily done
Conversion are done with std functions and any errors will be catched

```cpp
std::string stringvalue = inireader.GetString("beep", "boop");

bool boolvalue = inireader.GetBool("beep", "boop");

int intvalue = inireader.GetInt("beep", "boop");

int64_t int64value = inireader.GetInt64("beep", "boop");

float floatvalue = inireader.GetFloat("beep", "boop");

double doublevalue = inireader.GetDouble("beep", "boop");
```