## Some writing tips for JavaScript

1. When working on creating a class, ensure you follow the below points:
>* Define the class
>* Create the constructor for your instance variables
>* Define your methods
```JavaScript
class ClassName{
  constructor(i1, i2/*add in your instance variable for the class*/){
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

3. How to use main()
>To use a main function like in C, or the Driver call we all know and love from Java public static void main(String[] args), you should create a main() function definition:
```
def main():
 print("Hello Driver!")

if __name__ == "__main__":
  main()
```
This will ensure that the main() function will be the first to run given that the calling process is the script itself and not an import.
* [_Configuring Main Function_](https://www.geeksforgeeks.org/python-main-function/)
