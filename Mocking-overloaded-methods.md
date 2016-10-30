When talking about C++ versatility the first thing that comes into my mind is overloaded methods (operators).
Those methods at the first view could be considered as very hard or impossible to be mocked.

Maybe currently you are familiare with this constructions ```CREATE_MOCKER(&AClass::amethod)``` for mocking ```amethod``` from ```AClass```.

But what will happen if we have the following construction:

```cpp
class AClass
{
  public:
    int amethod()
    {
        return 0;
    }
    int amethod(int x)
    {
       return x;
    }
    int amethod(int x, int y)
    {
       return x+y;
    }
}
```

How are you going to mock ```amethod``` and make sure that you mocked the correct one?

The mocking construction is very simple. In the next example mockers for each method will be defined:

```cpp
// mocker for the method without parameters
auto mocker0 = CREATE_MOCKER((int (AClass::*)(void))&AClass::amethod);
// mocker for the method with one parameter
auto mocker1 = CREATE_MOCKER((int (AClass::*)(int))&AClass::amethod);
// mocker for the method with two parameters
auto mocker2 = CREATE_MOCKER((int (AClass::*)(void, int))&AClass::amethod);
```

What about if they where static methods?. We will have:


```cpp
// mocker for the method without parameters
auto mocker0 = CREATE_MOCKER((int (*)(void))&AClass::amethod);
// mocker for the method with one parameter
auto mocker1 = CREATE_MOCKER((int (*)(int))&AClass::amethod);
// mocker for the method with two parameters
auto mocker2 = CREATE_MOCKER((int (*)(void, int))&AClass::amethod);
```



