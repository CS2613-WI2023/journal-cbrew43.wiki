## Some writing tips for Racket

1. The IDE
> Racket has its own Integrated Development Environment known as DrRacket. This software will give you the following abilities:
>* You will be able to write code in the _*definitions*_ area (See Fig. 1.0)
>* You will be able to interact with the code you wrote or write local code in the interactions area. (See Fig. 1.1)

![DrRacketDefinitions](https://user-images.githubusercontent.com/94759915/220639095-06fc9dc7-1e83-4996-b427-ed0c17a0d6d4.png)
<p align="center">
Fig. 1.0
</p>

![DrRacketInteractions](https://user-images.githubusercontent.com/94759915/220639059-8991fd32-7e43-4679-a509-12daad05eed0.png)
<p align="center">
Fig. 1.1
</p>

* [_let bindings_](https://docs.racket-lang.org/guide/let.html)


2. The let statement
> Working with let statements will enable you to do local bindings for processing (which will come in handy when working with lists/recursion)
```Racket
(let ([me "Bob"]
        [myself "Robert"]
        [I "Bobby"])
    (list me myself I))
```
```bash
This will list:
'("Bob" "Robert" "Bobby")
```
* [_let bindings_](https://docs.racket-lang.org/guide/let.html)


---

