#Welcome to the easymock wiki!

EasyMock is a versatile solution to mock methods for easy testability of code. What is does? It tricks the CPU to call instead of the original function the mocked one whenever a call is made.

**Q: It's this fine?**

I totally fine because in your tests you don't want to test the functionality of the dependencies you just want to test the main functionality for which you are currently writing code code.

**Q: Is this behavior reversible?**

Yes!. After creating a mocker using ```CREATE_MOCKER``` you just have to do ```DISABLE_MOCKER(...)``` or ```CLEAR_MOCKER(...)``` to have back the original functionality

**Q: What about when I want to use again the mocker? How to enable it again?**

You just have to ```ENABLE_MOCKER(...)```

**Q: What if I have allot of mockers how to clear them in one easy call?**

Just use ```CLEAR_MOCKERS()``` and your done.


