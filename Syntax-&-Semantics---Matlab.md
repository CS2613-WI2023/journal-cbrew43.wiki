## Some writing tips for Matlab

1. The IDE
> Matlab has its own Integrated Development Environment known by its release cycle. The current that I am using is R2023a. This software will give you the following abilities:
>* You will be able to write scripts (See Fig. 1.0)
>* You will be able to write live scripts. (See Fig. 1.1)

![Scripts](https://user-images.githubusercontent.com/94759915/229876680-f4a6f7da-8926-46aa-91fd-48152233b18f.PNG)
<p align="center">
Fig. 1.0
</p>

> This will allow you to create larger scripts to handle processes which are more robust

![Live Scripts](https://user-images.githubusercontent.com/94759915/229877943-d5c7e6cc-7ba4-4c21-8010-84ba59368d98.png)
<p align="center">
Fig. 1.1
</p>
  <p align="center" style="font-style: italic; font-size: 0.8em; font-weight: bold;">As you can see, the live scripts enable you to make more concentrated scripts which enable more explanatory elements within the actual code.<br>The Scripts are best for automation and task reduction.</p>

* [_Differences in scripting methods_](https://www.mathworks.com/help/matlab/matlab_prog/what-is-a-live-script-or-function.html)


2. Functions
> You define functions in Scripts at the end of the file (due to matlab's procedural nature) and just like all other blocks of code are encapsulated by the declaration of the block and an _end_ statement as seen below.

```matlab
x = 5;
y = 10;
z = add_numbers(x, y);
disp(z);

function result = add_numbers(a, b)
    result = a + b;
end
```

3. Scope

> Scope of all types of procedural structures will not be dependent on indentation as with Python, or by curly braces as with heavily typed languages like Java or C. Instead, scope is defined merely by and end statement and the logical flow of execution.

```matlab
for variable = range
   t = cos(variable);
   if t < -0.88
      break
   end
   some statement
end
```

[_Code from this thread_](https://www.mathworks.com/matlabcentral/answers/252214-coding-a-conditional-for-loop#:~:text=MATLAB%20does%20not%20have%20conditional%20for%20loops.%20MATLAB,does%20not%20run%20the%20for%20loop%20at%20all.)