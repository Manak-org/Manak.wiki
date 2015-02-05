A benchmarkin case of Manak can perform testing with 'TEST' blocks. 
For example - 

```cpp
#define MANAK_AUTO_MAIN
#define MANAK_INIT
#define MANAK_SIMPLE_MODULE bench

#include <manak/manak.hpp>

MANAK_AUTO_BENCHMARK_CASE(B1)
{
  TEST
  (
    MANAK_ASSERT_TRUE(1 == 2);
  )
}
```

[HTML HERE](http://manak-org.github.io/Manak/html/samples/test_fr_1.html).

The failure message can seen in the detailed report of case 'B1'. The red color
indicates the test is failed. 

Test macros can only be used inside 'TEST' blocks. 'TEST' block create an 
environment suitable for testing, but it may slow down the code. Hence it is 
not advisable to put 'MEASURE' blocks inside the 'TEST' block, but it can be done
and the effect is same. Remember 'TEST' block creates a new scope while 'MEASURE'
block evaluates in the same scope. There can be multiple 'TEST' blocks. 

As the case is run for certain number of iteration, test is also run for that 
many iterations. This provides us with the concept success percentage which 
is very helpful in case of randomized tests. Let us assume the benchmark case 
is supposed to run for 10 iterations and the test passed for 8 iterations, then 
the success percentage is 8/10. You can provide the expected success percentage
with macros. Check out [Simple Module](http://manak-org.github.io/Manak/html/s_mod.html) and [Normal Module](http://manak-org.github.io/Manak/html/s_mod.html) for available macros. If the 
observed success percentage is greater than or equal to the expected success 
percentage the benchmark case is considered passed. 

For example - 
```cpp
#define MANAK_AUTO_MAIN
#define MANAK_INIT
#define MANAK_SIMPLE_MODULE

#include <manak/manak.hpp>

size_t test = 0;

MANAK_AUTO_BENCHMARK_CASE_IS(B1, 10, 75)
{
  TEST
  (
    MANAK_ASSERT_TRUE(test++ < 8);
  )
}
```

[HTML Output](http://manak-org.github.io/Manak/html/samples/test_fr_2.html).

As you can see from the output that case 'B1' is shown in green as the expected 
success percentage is satisfied. Although the common failure message is also 
shown in the detailed report. Another importatant thing to notice here is that
the expression in macros is evaluated exactly once. This is true for all the 
macros provided by Manak.

##Macros

###ASSERT Macros
With ASSERT macros, if the condition fails the execution of that iteration
is stopped immediately.

####MANAK_ASSERT_TRUE
Checks if the expression given evaluates to false else fails. If failed, terminates 
the current iteration. 

```cpp
MANAK_ASSERT_TRUE(1 == 1);
```

####MANAK_ASSERT_TRUE_MSG
Checks if the expression given evaluates to false else fails. If failed, terminates 
the current iteration. Custom failure message has to be given as second argument.

```cpp
MANAK_ASSERT_TRUE_MSG(1 == 1, "What is wrong with this compiler?");
```

####MANAK_ASSERT_FALSE
Checks if the expression given evaluates to false else fails. If failed, terminates 
the current iteration. 

```cpp
MANAK_ASSERT_FALSE(1 == 2);
```

####MANAK_ASSERT_FALSE_MSG
Checks if the expression given evaluates to false else fails. If failed, terminates 
the current iteration. Custom failure message has to be given as second argument.

```cpp
MANAK_ASSERT_FALSE_MSG(1 == 2, "What is wrong with this compiler?");
```

###CHECK Macros
With CHECK macros, if the condition fails the failure is reported but the test
continues. 

####MANAK_CHECK_TRUE
Checks if the expression given evaluates to false else fails. In case of failure,
the failure is reportd and test continue.

```cpp
MANAK_CHECK_TRUE(1 == 1);
```

####MANAK_CHECK_TRUE_MSG
Checks if the expression given evaluates to false else fails. In case of failure,
the failure is reportd and test continue. Custom failure message has to be given 
as second argument.

```cpp
MANAK_CHECK_TRUE_MSG(1 == 1, "What is wrong with this compiler?");
```

####MANAK_CHECK_FALSE
Checks if the expression given evaluates to false else fails. In case of failure,
the failure is reportd and test continue.

```cpp
MANAK_CHECK_FALSE(1 == 2);
```

####MANAK_CHECK_FALSE_MSG
Checks if the expression given evaluates to false else fails. In case of failure,
the failure is reportd and test continue. Custom failure message has to be given 
as second argument.

```cpp
MANAK_CHECK_FALSE_MSG(1 == 2, "What is wrong with this compiler?");
```