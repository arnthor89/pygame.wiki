## [Link to  funciton](https://github.com/arnthor89/pygame/blob/master/src_py/threads/__init__.py#L238)
# Description
The function works similar to a map function but works out of a pools of threads to execute given task. The function is not completely finished, as there is still some TODOs in the source code.    

# Complexity
The complexity in this function comes for the constant checking if there is any more threads. During the execution of the function if statements check if the pool of given threads are free or busy. Some of the complexity also comes from the error checking. If one of the threads detects an error, exceptions are thrown.

# Refactoring strategy
Since the way of checking availability of threads are done continuously through the method, one way to refactor it could be to put it inside a loop. And at the entry and exit point of this loop look at the resources available and decide if to continue, wait or return.