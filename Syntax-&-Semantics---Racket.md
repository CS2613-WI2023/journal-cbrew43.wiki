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
---
* #### let

Work with values that are in the local definition
```Racket
(define (checker p1 p2)
  (let ([p12 (hc-append p1 p2)]
        [p21 (hc-append p2 p1)])
    (vc-append p12 p21)))
```
```Racket
Calling it:
> (checker(colorize(square 25) "red")
          (colorize(square 25) "black"))
```

Output: 

![letCheckerpattern](https://user-images.githubusercontent.com/94759915/220645411-268cc9f3-d429-484c-82ad-a211ce8c5540.png)

---
* [_let bindings_](https://docs.racket-lang.org/quick/index.html)


---
3. fundamental knowledge
Racket is processed from left to right with only the requirement of exterior parenthesis to denote the function being called.

A simple example of this would be something like this:
```Racket
(iterator filename) ;will call an iterator function with a filename
```
(It can get a little messy, but hey, this is why it's called beautiful racket!)
```Racket
;Don't worry about it....
(/ (* (expt -1 k-val) (expt z-val (+ (* 2 k-val) 1))) (factorial (+ (* 2 k-val) 1)))
```

---

3. Conditionals
>In racket there are two kinds of conditionals, ones you'll use all the time and ones you won't!

* #### Working with cond!
> Cond is a conditional chain much like the switch statement in Java. It will have a sequence of cases in which it will identify a match, and if no match, will hit the else default.
```Racket
;sequence of conditionals
(cond 
    (cond[(string=? string1 "hello!")
       (printf"~a\n" string1)]
       [(and (string=? string1 "goodbye") something-else)
       (printf"Sure...\n" )]
       [empty? line)
       (printf"Nothing there...\n")]
       [else
        (printf"All cases did not match!\n")])
```
> The if statement is useful for very little, but here's an example.
```Racket
;this will check the value of k, if it is 0, return true, otherwise return false
(define (true-or-false k)
  (if (= 0 k)
      #t
      #f)
  )

```

