```cpp
#include <iostream>

#include "gmock/gmock.h"
#include "gtest/gtest.h"
#include "easymock.h"

std::string cfunc() {
    return "Non mocked.";
}

TEST(test, CFUNC_MOCKER) {
    EXPECT_CALL(*CREATE_MOCKER(&cfunc), MOCK_FUNCTION())
               .Times(::testing::Exactly(1))
               .WillOnce(::testing::Return("Hello world."));
    EXPECT_EQ("Hello world.", cfunc());
}
```