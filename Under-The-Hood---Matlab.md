## Describing what's happening under the hood in Matlab
> This section will help with understanding what is happening behind the scenes in your project to make things work. It will handle questions like:
>* How does this language get interpreted?
>* What data is passed between functions?

---
#### Garbage Collector
> Matlab has a garbage collector similar to Java, which will handle the cleaning of data which is no lounger bound in the program's scope. It is actually built on top of Java's garbage collector.

* [_Garbage Thread_](https://stackoverflow.com/questions/1446281/matlabs-garbage-collector)

---

#### Backend development
> Matlab was built in C/C++ primarily, but as stated previously, does have some of its functionality built in Java. (Also a ton of supported packages are built in Matlab itself.
---