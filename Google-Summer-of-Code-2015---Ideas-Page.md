##1. Adding Memory Usage Statistics to Manak
###Brief Explanation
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
Understanding of C++ Exception Handling as the entire project will be almost based on it.
###Expected Results:
 - WARNING and COMPARISON macros implemented completely(to be least)
 - Give verbose errors on core exception and segfaults

####Difficulty: Medium