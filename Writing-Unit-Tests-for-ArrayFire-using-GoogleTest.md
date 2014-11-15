ArrayFire uses GoogleTest framework for implementing unit tests for the library functions. Pick any file c++ source file in the folder `arrayfire/test` to get a quick look of how the unit tests in general look like. You can follow the below procedure to implement the unit tests. Using these guidelines is not mandatory, they are only provided in case someone needs a starting point.

* Name the unit test source file after the new function you are adding. For example, if you are implementing median filter and the API for it says `medfilt`, name the file `medfilt.cpp`.
* Add the license statement.
* Make sure to include the following headers
    * `gtest/gtest.h` - to use GoogleTest framework.
    * `arrayfire.h` - to use arrayfire library.
    * `af/dim4.hpp` & `af/traits.hpp` - these are auxiliary headers used by arrayfire.
    * `testHelpers` - this is optional, it has utility functions you can use to read test data from disk.
* Create a template class such as below to setup tests for multiple types.
```c++
template<typename T>
class MedianFilter : public ::testing::Test
{ // You can name the class after the function 
  // you writing tests for
    public:
        virtual void SetUp() {
            // Any initialization that all tests 
            // need to see can go here
        }
};
```
* Create the list of data types for which you need to test the function.
```c++
    typedef ::testing::Types<float, double, int, 
                             uint, char, uchar> TestTypes;
```
* Register the types with the class you created earlier.
```c++
TYPED_TEST_CASE(MedianFilter, TestTypes);
```
* That's it, that is pretty much what you need to write a unit test. Your unit test skeleton would like below.
```c++
TYPED_TEST(MedianFilter, SYMMETRIC_PAD) 
// second argument to TYPED_TEST is your test name
{   
    // Your testing code goes here.

    // Use the keyword TypeParam to refer to the types 
    // you registered with class MedianFilter

    // The tests are instantiated and run for each type you have 
    // registered during the call TYPED_TEST_CASE
}
```
* You can also use `TEST()` macro instead of `TYPED_TEST()` in which case none of the above steps are required to write a unit test. Your unit test would like below. Depending on the type of testing style your function requires choose whatever fits yours needs. In the case of `TEST()`, one would have to write test for each type individually which may be what some one needs in certain situations.
```c++
TEST(MedianFilter, SYMMETRIC_PAD_F32)
{
 // Your testing code goes here
}
```

Existing unit tests under `arrayfire/test/*.cpp` are always a good starting point for getting an idea of how unit tests can be written if you are not familiar with GoogleTest Framework.