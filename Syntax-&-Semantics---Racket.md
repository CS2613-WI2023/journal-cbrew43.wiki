## Some writing tips for Racket

1. The let statement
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

