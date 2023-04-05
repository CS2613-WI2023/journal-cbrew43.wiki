## Describing the Supported Paradigms in Matlab
>This section will help with understanding why you would use Matlab. It will handle questions like:
>* What paradigm(s) are supported?
>* How are the paradigm's components supported?

---

##### Object Oriented Programming (OOP)
The four components of Object Oriented Programming are:
1. Abstraction
2. Encapsulation
3. Inheritance
4. Polymorphism

> * Geeks for Geeks has a very interesting article which describes all of the ways Matlab supports these paradigms linked [_here_](https://www.geeksforgeeks.org/object-oriented-programming-oops-in-matlab/).
> * There is also information on matlab's website about OOP in matlab which you can read about [_here_](https://www.mathworks.com/help/matlab/matlab_oop/why-use-object-oriented-design.html).




##### Abstraction and Procedural Programming

As with any OOP language, Matlab enables programmers to abstract away code in reusable chunks. This is done by creating object classes which will have functions relevant to that object.
```matlab
x = 5;
y = 10;
z = add_numbers(x, y);
disp(z);

function result = add_numbers(a, b)
    result = a + b;
end
```

---

#### Polymorphism

```matlab

% MATLAB program to illustrate Classes
classdef adder
	
	% Attributes of a class are defined
	% in properties block
	properties
		value
	end
	
	% Function/Methods of class are defined
	% in methods block
	methods
		function res = addVal(obj)
			res = obj.value+obj.value;
		end
	end
end

```
[_Courtesy of Geeks4Geeks_](https://www.geeksforgeeks.org/object-oriented-programming-oops-in-matlab/)