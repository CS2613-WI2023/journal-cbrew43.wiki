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


2. Embed parameters into strings by using the formatter f string literals.
>This will enable you to add in variables to your string without having to break up the literal as so:
```
HeadHall = [["Engineering", "Choice 1"], ["CS", "Choice 2"]]
for i, package in enumerate(p_choices):
    print(f"{i}: {HeadHall[0]} is {HeadHall[1]}")
```
The output of the above would be:
```
0: CS is Choice 1
1: Engineering is Choice 2
```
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
* [_Formatting Strings_](https://stackoverflow.com/questions/58233423/what-does-f-mean-before-a-string-in-python)
* [_Configuring Main Function_](https://www.geeksforgeeks.org/python-main-function/)
