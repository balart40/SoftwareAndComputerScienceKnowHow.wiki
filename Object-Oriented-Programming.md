# Welcome to the Object Oriented Programming Wiki

<br />

* Table Of Contents
    * Theory
        * [Object Oriented Programming Paradigm](#object-oriented-programming-paradigm)
        * [OOL Main Characteristics](#ool-main-characteristics)

<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />

## object oriented programming paradigm
* "The world can be seen/abstracted as a set of **objects** .
    * The concept of an **object** is that it has **attributes** and **behavior** (functions)

<br />

## ool main characteristics
The main characteristics of Object Oriented Languages are listed below
1. **Abstraction**
    * Denotes the process of identify the essential characteristics (attributes and actions) of an object that distinguish it from other objects.
    * The **abstraction** process consists in the following 
        1. Identify the object
        2. Identify it's attributes
        3. Identify it's behavior or "actions" (functions)
            * Algorithms of structured programing 
    * Finally translate and implement the aforementioned to a OOL
2. **Encapsulation**
    * By the **abstraction** of the object, OOL "Hide" the details of the implementation of an object
    * Restricts the access to the objects components, functions, etc.
3. **Modularity**
    * Is the degree to which a system’s components or a problem can be divided and made up of relatively independent components or parts (small solutions) which can be combined among them.
    * This property allow the reusability of modules (code)
4. **Association** and **Aggregation**
5. **Inheritance**
    * The ability of an object of inherit (re-use) attributes and behavior (functions)
6. **Polymorphism**
    * The property that different implementations perform the same function/behavior.
    * Its the property that different objects (for the sake of this example polygon objects) can perform the same action (function, in this case area, example: rectangle.area() and triangle.area()), i.e. allows an operation (area) to have the same name in different type of objects (classes, rectangle, triangle) and be implemented in different manner in each one of such type of objects.
    * From the aforementioned 2 additional properties of the objects functions can be described
        * Function Overriding
            * For the sake of this example the parent class will be polygon 
            * 3 subclasses: Rectangle, Triangle and Hexagon
            * Each class will inherit the function or area from polygon, but on each one you will overwrite the function of area defining it based on the objet properties (sides, base, height, etc.) 
        * Overloading
            * When the arguments of the object's function changes the function will behave accordingly
            * In this case you can define 2 area functions for the triangle class
            * normal area which could be called as follows
```
triangleClassInstanceObject.area()
```

            * And write the functions for the equilateral area which receives 1 side as argument
```
triangleClassInstanceObject.area(side)
``` 
           