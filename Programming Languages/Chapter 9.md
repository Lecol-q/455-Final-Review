Chapter 9 (Only a few ideas that tie back to earlier chapters)  
General concepts:  
- Just section 9.3  
- 
Check Your Understanding Questions:  
p440 13, 19, 20  ([[#Section 1]])
p461 36 ([[#Section 2]])

# Section 1
## 13. What are private types in Ada?
**Private types in Ada** allow programmers to hide a type's internal representation by placing its definition in the private section of a package. The public section only declares the type and provides operations that other parts of the program can use. This supports data hiding and encapsulation by preventing outside code from directly accessing the type's internal structure.

## 19. How do the rules for member name visibility in Smalltalk and Objective-C differ from the rules of most other object-oriented languages?
In Smalltalk and Objective-C, at runtime, calls can be made to any function

```
"Java inner classes can access arbitrary members of their enclosing class because each inner-class instance maintains a hidden reference to its associated outer-class instance. Most other languages restrict nested classes to accessing static members of the outer class."
```
## 20. How do inner classes in Java differ from most other nested classes?
In Java, inner classes are therefore part of the outer class.
- Java classes can be nested inside methods

# Section 2
## 36. What is an abstract method (also called a pure virtual method in C++ and a deferred feature in Eiffel)
An **abstract method** is a method that is declared in a class but has **no implementation (method body)**. It defines what a method should do, but leaves the actual implementation to a subclass.

