# Why the stories are the way they are
The documentation process has brought us to the point of breaking down the use cases we wrote into small testable stories. The goal of these stories is to be on a scope small enough that they are not really dependent on other stories, and you should not have to wait for someone to finish their work before you can start

# An example story
Here is an example story we have that we will be using throughout the rest of this example:
```
As the client system, when the StateManager is in GetUsername state, 
I should ask the user to enter a username and wait for a response
```
This story tells us a lot of information we can use to set up an individual test, regardless of what others have coded so far

## Understanding the problem
Since the story starts with as the client system, we know we are working in the windows code. The goal of this code is to simply prompt the user to enter a username and only when the current state is GetUsername. Lets look in StateManager.h to look at what is already defined:

## Header files
Header files act as libraries. They list all structures and methods associated in the library.
``` C
#ifndef StateManager_H
#define StateManager_H

typedef enum state_type {GetUsername,
                    GetPassword,
                    GetColorType,
                    VerifyCredentials,
                    Logging} stateType;

#endif
```
We see that all that is defined is a struct of different states.

It may seem a little weird writing a test for this story. How do we test what is printed to the console with printf? 

Well, we know that the message "Enter your username:" should only be printed when the state is GetUsername. We should write a method that returns the right string on the current state. We can then test the string that is returned from our method.

## Test First
We are trying to always write tests first that fail. The goal is to make the test pass. Once the test passes we are assured that we accomplished our goal.

Go to /windows/tests/unit_tests and start editing statemanager_test.c:
``` C
#include "../../headers/StateManager.h"
#include <check.h>
```
We include the methods and structures required that we will be defining in the header file. 

Next we will write a test the will fail:
``` C
START_TEST (ask_get_username)
{

  // initialize state
  stateType state = GetUsername;

  char *question = getQuestion(state);

  ck_assert_str_eq(question, "Enter your username");
}
END_TEST
```
Thats our test. Now use this template below to finish the file. It is similar and better explained in the other wiki pages
```C
// create a suite to run the tests
Suite *first_suite(void)
{
  Suite *s;
  TCase *tc_core;

  s = suite_create("My First Test");

  // Core test case
  tc_core = tcase_create("Core");

  tcase_add_test(tc_core, ask_get_username);
  suite_add_tcase(s, tc_core);

  return s;
}

int main(int arc, char **argv)
{
  int number_failed;
  Suite *s;
  SRunner *sr;

  // instantiate the test suite
  s = first_suite();
  sr = srunner_create(s);

  srunner_run_all(sr, CK_NORMAL);
  number_failed = srunner_ntests_failed(sr);
  srunner_free(sr);
  return 0;
}
```
## Compile and run
Add this to CMakeLists.txt if it isnt already present
```
# StateManager Tests
add_executable(statemanager_test_exec ../lib/StateManager.c unit_tests/statemanager_test.c)
target_link_libraries(statemanager_test_exec check m pthread rt)
```
The first line compiles the code. In order to compile, we need StateManager.c - a file that holds all of the implementation of methods defined in StateManager.h. 

We also need to include statemanager_test.c - the program we actually want to make. This list should include all files that hold methods we need to run the tests

Next run the following lines in the shell if you dont have a build directory within the windows/tests
``` bash
$ mkdir build && cd build # unless the build directory exists
$ cmake -G "Unix Makefiles" ..
# you should see this message if successful
# -- Configuring done
# -- Generating done
# -- Build files have been written to: /home/zbrown/Documents/index/windows/tests/build
$ make
```
Make will return this error among others:
```
statemanager_test.c:(.text+0x31): undefined reference to `getQuestion'
collect2: error: ld returned 1 exit status
make[2]: *** [statemanager_test_exec] Error 1
make[1]: *** [CMakeFiles/statemanager_test_exec.dir/all] Error 2
make: *** [all] Error 2
```
This is saying that the program cant find the getQuestion method, because we didnt create it yet.

To create the method add it first to the StateManager.h
``` C
#include <string.h>
#include <stdlib.h>
#include <stdio.h>

#ifndef StateManager_H
#define StateManager_H

typedef enum state_type {GetUsername,
                    GetPassword,
                    GetColorType,
                    VerifyCredentials,
                    Logging} stateType;

// get the proper question to ask the user
char *getQuestion(stateType state);

#endif

```

And add the method to StateManager.c
``` C
#include "../headers/StateManager.h"

char *getQuestion(stateType state)
{

}
```
Run make will remove the errors
```
$ make
$ ./statemanager_test_exec
Running suite(s): My First Test
0%: Checks: 1, Failures: 0, Errors: 1
/home/zbrown/Documents/index/windows/tests/unit_tests/statemanager_test.c:7:E:Core:ask_get_username:0: (after this point) Received signal 11 (Segmentation fault)
``` 
We compiled our code, but the test failed. Lets add some implementation to try and get it to pass now:
``` C
char *getQuestion(stateType state)
{
  char *question = NULL;
  switch(state){
    case GetUsername:
      question = (char *)malloc(sizeof(char)*(strlen("Enter your username:")+1));
      sprintf(question,"%s", "Enter your username:");
      break;
  }
  return question;
}

```
Now we recompile and run the tests:
``` bash
$ make
$ ./statemanager_test_exec
Running suite(s): My First Test
100%: Checks: 1, Failures: 0, Errors: 0
```
Great! now we have a test that passes and returns a string based on the proper state. Hopefully other developers working on similar stories will make tests and build upon the work we started here

Next we are gonna add a method that actually prints the message we returned from getQuestion
I personally dont know how to easily test what is written to the console during a print statement. But we since we called malloc - we should write a method to free up that data once we are done with it.

## Another test
``` C
START_TEST(print_question)
{
  // get question
  stateType state = GetUsername;
  char *question = getQuestion(state);
  askQuestion(&question);

  // test that it is NULL
  ck_assert(question == NULL);
}
END_TEST

// create a suite to run the tests
Suite *first_suite(void)
{
  Suite *s;
  TCase *tc_core;

  s = suite_create("My First Test");

  // Core test case
  tc_core = tcase_create("Core");

  tcase_add_test(tc_core, ask_get_username);
  // add the new test
  tcase_add_test(tc_core, print_question);
  suite_add_tcase(s, tc_core);

  return s;
}
```
Compiling and running the test will fail like it did before. I am going to show the final results
``` C
#include <string.h>
#include <stdlib.h>
#include <stdio.h>

#ifndef StateManager_H
#define StateManager_H

typedef enum state_type {GetUsername,
                    GetPassword,
                    GetColorType,
                    VerifyCredentials,
                    Logging} stateType;

// get the proper question to ask the user
char *getQuestion(stateType state);

// ask the question to the user
void askQuestion(char **question);

#endif
```

``` C
// StateManager.c
void askQuestion(char **question)
{
  // print the question
  printf("%s\n",*(question));
  
  // free up the allocated memory
  free(*(question));

  // set the pointer to NULL
  *(question) = NULL;
}
```
Now we have two tests that together accomplish the goal we set out to do! The code we wrote is independent of any other stories. While it is true that the user is prompted to enter the username first, this exact code could have been written to instead be asked for the password. Because our stories depend upon the current state of the program, all we have to do is initialize in our tests the current state to be whatever we need to perform our tests, regardless of if these states were implemented properly by others.

I hope that was helpful