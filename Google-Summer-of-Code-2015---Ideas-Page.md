##1. Adding Memory Usage Statistics to Manak
###Brief Explanation:  
Currently a unit in Manak can time and test the code, but it would be nice to incorporate the memory consumption stats of each unit. When 2 implementations passes all the tests, they can be compared against each other with the comparison framework given in Manak, but the comparison currently is only based on time measurements. But In some situation the memory consumption is a deciding factor. Taking inspiration from Valgrind which tracks every assigned memory, Manak would like to start with computing total memory usage of every benchmark and test case. 
###Referenced GitHub Issue(s): [#2](https://github.com/Manak-org/Manak/issues/2)
###Useful Links: 
 - http://stackoverflow.com/questions/910172/track-c-memory-allocations
 - http://www.codeproject.com/Articles/393957/Cplusplus-Memory-Leak-Finder
 - http://www.cyberplusindia.com/blog/index.php/2008/10/18/overloading-new-and-delete-operators-in-c/

###Knowledge Prerequisite: 
A very good command over C++ language
###Expected Results: 
Memory consumption stats for each case in Manak
####Difficulty: High

##2. Improvement of Testing Framework
The current testing framework of Manak is very basic and offers very litte options for users. It would be better to provide wide variety of usefull macros which can print better failure messages. The referenced GitHub issues provides some starting points. The other thing the testing framework is lacking is environment setup, like to catching core c++ exception and maybe even segfaults. The provided links may be helpful in understanding how to do it, but still the major work remains in integrating it with the current framework. Any more useful improvements will be happily accepted. 
###Referenced GitHub Issues: [#19](https://github.com/Manak-org/Manak/issues/19), [#18](https://github.com/Manak-org/Manak/issues/18), [#17](https://github.com/Manak-org/Manak/issues/17)
###Useful Links:
 - http://www.cplusplus.com/doc/tutorial/exceptions/
 - http://stackoverflow.com/questions/2350489/how-to-catch-segmentation-fault-in-linux

###Knowledge Prerequisite: 
Understanding of C++ Exception Handling as the entire project will be based on it.
###Expected Results:
 - WARNING and COMPARISON macros implemented completely(to be least)
 - Give verbose errors on core exception and segfaults

####Difficulty: Medium

##3. Responsive Output Generation 
###Brief Explanation: 
The current output is verbose but lacks the responsive user interface. A good thing to add would be a tree view which will show the hierarchy of suites and cases. Also currently the comparison part is handled by C++, it would be better for the output(The generated HTML page, add some scripting code for loading) to handle it. That way to compare a new implementation with many older implementations we don't have to run the new implementation again and again with different command line arguments, just generate a ouput of the new implementation and let the output worry about the comparison. Maybe in the future this can be used to load multiple files for comparison(maybe generate graphs). This will also imply that we need to store the results in well constructed form(like XML) so that responsive output can load the previously stored results easily. The project will involve generation of responsive output which will have a mechanism to load a previously stored results for comparison. It will also involve support for XML(or similar) report generation which will be loaded by the responsive output.
###Referenced GitHub Issues: None
###Useful Links: 
 - Take a look at Doxygen output(might be a good way to start with the tree view)
 - http://en.wikipedia.org/wiki/XML - For XML

###Knowledge Prerequisite: 
Everything involved in this project can be learned while doing it, some design skiils can come handy
###Expected Results:
 - Responsive output
 - Save the results in a well constructed format
 - Output should be able to load the old saved results at user's wish for comparison
 - Loading multiple files for compaison will be a bonus

####Difficulty: Easy

##4. Multithreading Support for Manak
Currenty any single case in Manak is run on a single thread, but in some situations user would like to check the performance of a function on multiple threads. Like iterations, tolerance and success percentage, another parameter should be given to user which will determine the number of threads this function will run. The project will also involve solving all the race condition occuring in global registration. These race conditions can occur while meauring time or registering the failure of the test. Check out the developer documntation of modules manak::TestMonitor and manak::ManakSuite for more information. Another issue which remains unsolved is how to deal with the collective information received from multiple threads. Some measure has to be given which combines this collective information into one index.  

###Refernecd GitHub Issues: [#20](https://github.com/Manak-org/Manak/issues/20)
###Useful Links: 
 - http://www.bogotobogo.com/cplusplus/multithreaded4_cplusplus11.php

###Knowledge Prerequisite:
Hands on experiance with C++ multithreading 
###Expected Results:
 - User should be able to run a case on certain number of threads
 - Manak should be abl to provide the user with an index based on the information collected from multiple threads
 
####Difficulty: Hard