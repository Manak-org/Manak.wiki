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
###Difficulty: #####High