```cpp
#include <iostream>

#include "gmock/gmock.h"
#include "gtest/gtest.h"
#include "easymock.h"


string cfunc() {
    return "Non mocked.";
}

TEST_F(Test, CFUNC_MOCKER) {
    EXPECT_CALL(*CREATE_MOCKER(&cfunc), MOCK_FUNCTION()).Times(Exactly(1)).WillOnce(Return("Hello world."));
    EXPECT_EQ("Hello world.", cfunc());
}

```