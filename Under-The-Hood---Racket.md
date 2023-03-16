## Describing what's happening under the hood in DrRacket
>This section will help with understanding what is happening behind the scenes in your project to make things work. It will handle questions like:
>* How does data get allocated?
>* How does this language get interpreted?
---

## Value allocation
> Data is allocated procedurally in Racket
```Racket
;defining executable function
(define (extract str)
  (substring str 4 7))
```

---
