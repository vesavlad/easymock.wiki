```cpp
#include <iostream>


#include "gmock/gmock.h"
#include "gtest/gtest.h"
#include "easymock.h"


string cfunc() {
    return "Non mocked.";
}

```