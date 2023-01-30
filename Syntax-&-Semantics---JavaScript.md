## Some writing tips for JavaScript

1. When working on creating a class, ensure you follow the below points:
>* Define the class
>* Create the constructor for your instance variables
>* Define your methods
```JavaScript
class ClassName{
  /*add in your instance variable for the class*/
  constructor(i1, i2){
    this.i1 = i1 //instance variable 1
    this.i2 = i2 //instance variable 2
  }
  method1(){
    return this.i1 //return an instance variable of the class
  }
}
```
* [_Classes_](https://www.w3schools.com/js/js_classes.asp)


---


2. Instantiation of variables
>Variables in JavaScript are defined either as let or var. The difference between the two is that *let* is a locally instantiated variable which means it will be scoped to the current braced code. However, you can use *var* to instantiate something global, or at least that is scoped to the entire function regardless of bracing.
```JavaScript
/*Code primarily sampled from below Reference.*/
function var() {
  var global = 1;   /*This variable is global in the function scope*/
  {
    var global = 2;  // same variable! -> Updates reference
    console.log(global);  // 2
  }
  console.log(global);  // 2
}

function let() {
  let local = 1; /*This variable is scoped to its braced code*/
  {
    let local = 2;  // different variable
    console.log(local);  // 2
  }
  console.log(local);  // 1
}
```
* [_Variable Instantiation Reference_](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/let)

---

3. Template Strings
> Template Strings are Strings enclosed by _`_ with embedded placeholders that are variables defined at runtime. This is useful for custom String output, and also diagnostics.
```JavaScript
/* This function will return 2 lines of formatted strings */
function birthday_info(name, month, day, year, age){
  let stringify = `${name}: (Birthday: ${month}/${day}/${year})
  \tAge: ${age}`
  return stringify
}
```

* [_Template String Docs_](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Template_literals)

---

4. Decimal Representations
> You can cast a value to any number of decimal places you'd like by using the ```JavaScript toFixed()``` function call with the number of places as argument. (0 is the default value)

```JavaScript
let initial = 10
return initial.toFixed(1)
```
```bash
Output: 10.0
```
* [_Casting toFixed()_](https://www.w3schools.com/jsref/jsref_tofixed.asp)

---

5. Inheritance
> The below example will show you a basic parent-child relationship between Car and Model which was an example posted on the referenced work.
```JavaScript
class Car {
  constructor(brand) {
    this.carname = brand;
  }
  present() {
    return 'I have a ' + this.carname;
  }
}

class Model extends Car {
  constructor(brand, mod) {
    super(brand);
    this.model = mod;
  }
  show() {
    return this.present() + ', it is a ' + this.model;
  }
}

let myCar = new Model("Ford", "Mustang");
```
##### By calling myCar.show():
```bash
I have a Ford, it is a Mustang
```

* [_Inheritance_](https://www.w3schools.com/js/js_class_inheritance.asp)
