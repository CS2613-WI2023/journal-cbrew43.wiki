## Describing the Supported Paradigms in JavaScript
>This section will help with understanding why you would use JavaScript. Is will handle questions like:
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

As with any OOP language, JavaScript enables programmers to abstract away code in reusable chunks. This is done by creating object classes which will have functions relevant to that object.
```JavaScript
class Horse{
  ...
  ...
  ...
/*Abstract the code for printing out the cost of a lesson*/
  getHorseInfo(){
    let stringify = `Lesson with: ${this.name} (age: ${this.age})
    \tSaddle: ${this.saddle.materials()} (width: ${this.saddle.width()}cm)`
    return stringify
  }
}

```

* [_Abstraction_](https://www.javatpoint.com/javascript-oops-abstraction#:~:text=JavaScript%20Abstraction,shows%20only%20the%20required%20one.)



---

##### Procedural Programming


* [_Procedural Object Notation_](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Objects/Basics)
