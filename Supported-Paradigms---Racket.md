## Describing the Supported Paradigms in Racket
>This section will help with understanding why you would use Racket. Is will handle questions like:
>* What paradigm(s) are supported?
>* How are the paradigm's components supported?

---

##### Object Oriented Programming (OOP)
The four components of Object Oriented Programming are:
1. Abstraction
2. Encapsulation
3. Inheritance
4. Polymorphism


##### Abstraction

As with any OOP language, Racket enables programmers to abstract away code in reusable chunks. This is done by creating object classes which will have functions relevant to that object.
```Racket
(class object%
  (init size)                ; initialization argument
 
  (define current-size size) ; field
 
  (super-new)                ; superclass initialization
 
  (define/public (get-size)
    current-size)
 
  (define/public (grow amt)
    (set! current-size (+ amt current-size)))
 
  (define/public (eat other-fish)
    (grow (send other-fish get-size))))
```
> On top of this, there is much more in the documentation on the inherritance, encapsulation, and polymorphism on [_their guides!_](https://docs.racket-lang.org/guide/)


* [_Classes and Objects_](https://docs.racket-lang.org/guide/classes.html)



---

##### Functional Programming
> Racket will support first class functions as well as immutable data-structures.
```Racket
;immutable data structure, the vector!
#(1 2 3) ; => '#(1 2 3)
```

* [_More on Vectors here!_](https://learnxinyminutes.com/docs/racket/)
