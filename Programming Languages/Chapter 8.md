Chapter 8 (Just a few basic concepts)  
General concepts:  
• Just sections 8.0-8.2 and 8.6  
• The role of Heaps and Stacks (also seen in Chapter 3)  
• Array address calculations. (Example 8.25, Figures 8.8 and 8.9)  
Check Your Understanding Questions:  
p374 9, 10, 12, 15, 16 ([[#Section 1]])
p387 22  ([[#Section 2]])
p398 25  ([[#Section 3]])
p402 34, 36  ([[#Section 4]])
p440 13 (NOTE: Technically in Chapter 9, but only this one concept)



# Section 1
## 9. Why do compilers typically allocate space for arguments in the stack, even when they pass them in registers?
- Saves calls when needed later
- Sometimes the space required is bigger than memory
- 

## 10. List the optimizations that can be made to the subroutine calling sequence in important special cases (e.g., leaf routines).
- When a subroutine does not need to call on another subroutine it would not need to access the stack or registers
- A leaf routine is a a call where it does not need to call on another subroutine. Therefore it wouldn't need to save its return address anywhere

## 12. Under what circumstances is it desirable to expand a subroutine in-line?
In-line expansion refers to copying the values where the functions would be

*Before inline expansion using C as an example*

```
int square(int x) {
    return x * x;
}

int main() {
    int result = square(5);
    return 0;
}
```
The call would be made to the function and the function would invoke a response

however,

*With in-line expansion*

```
int main() {
    int result = 5 * 5;
    return 0;
}
```

it effectively copies the value and replaces the function call

`"The compiler essentially copies the function's operations into the calling location."`

`The compiler essentially **replaces the function call with the function's actual instructions**, rather than executing a separate function.`

replaces the function call with the function's actual instructions. 

- So it copies the instructions in place of the function

This is an optimization as it reduces the overhead. Less stack frame maintenance which include less memory allocation for a stack frame, less subroutine calls, etc.

May be larger in execution size


# Section 2
## 15. Explain the rationale for READONLY parameters in Modula-3
To prevent side effects from taking place. It safely allows the sub routine to check it without modifying it. It combines the pros of reference parameters with the safety of value parameters. 

## 16. What parameter mode is typically used in languages with a reference model of variables?
call/pass by reference

## 22. What are default parameters? How are they implemented?
default parameters are also known as optional.

*For example*
this is a made up language
```
func int add(x = 5, y = 1) {
	return x + y;
}
```

If you call `add();` with no parameters it will use the default values that was declared in the parameters

However, the programmer can still pass in their own values when calling on the function
`add(6, 7)`

Now lets say you have
```
func int add(x = 5, y) {
	return x + y;
}
```

the programmer will have to pass in a value for y
`add(1)`

# Section 3
## 23. What are named (keyword) parameters? Why are they useful? (Was not actually included for the practice questions)
*keyword* parameters are *named* parameters that you can use when calling a function

*For example, in Python*
```
def introduce(name, age, major):
    print(f"My name is {name}, I'm {age}, and I study {major}.")

# Positional arguments
introduce("Collin", 22, "Computer Science")

# Keyword arguments
introduce(age=22, major="Computer Science", name="Collin")
```

It is positional but you can also set the parameters in any order by stating so

## 25. Describe three common mechanisms for specifying the return value of a function. What are their relative strengths and drawbacks?

1. **Explicit return statement**

*Java*
```
public static int add(int x, int y) {
    return x + y;
}
```

Typical return statement seen in modern languages

- **Strength**: Clear, explicit, and allows early termination of a function.
- **Drawback**: When calculating a return value incrementally, you may need an additional temporary variable.

2. **Assignment to the function name**

*Pascal*
```
function add(x, y: integer): integer;
begin
    add := x + y;
end;
```

Older languages allowed the programmer to assign values to the function name

Instead of a `return` statement, we assign the function name with variables so the return would be `x + y`

so when you invoke this function such as
```
add(5, 3)
```

the function will return `8`

- **Strength:** Doesn't require a separate return statement.
- **Drawback:** The function name becomes a special variable. This can create problems with variable scope and nested declarations that hide the function name.

The draw back can cause complications due to the function being used like another variable. 

```
"For example, imagine a nested function or variable also named add.

That could interfere with the original function's ability to assign its return value.

This creates an additional restriction on how variables and functions can be declared."
```

3. **Function body expression**

Languages like Lisp, ML, and Algol 68 allow the function's body itself to determine the return value.
The value of the expression is automatically the function's return value.

```
def add(x, y):
    x + y
```

- **Strength:** Less syntax and no explicit return statement needed.
- **Drawback:** Can be less intuitive for programmers accustomed to imperative languages with explicit return statements.

# Section 4
## 34. Explain why it is useful to define exceptions as classes in C++, Java, and C#.
It is useful for three reasons
- Encapsulation of information
	- An exception object can store additional information about the error, such as the error message, the location where it occurred, or the value that caused it.
- Inheritance
	- Programmers can create specialized exception classes that inherit from a general exception class. For example, `ArithmeticException` and `NullPointerException` can inherit from a broader `Exception` class.
- Flexible exception handling
	- Through inheritance, a catch block can handle either a specific exception or a broader category of exceptions. This allows programmers to handle related errors together without writing a separate catch block for every possible exception.

## 36. How do the exception handlers of a functional language like ML differ from those of an imperative language like C++

The main difference is that **ML uses exceptions within its functional expression-based model, whereas C++ uses exceptions within an imperative, statement-based model.**

- **ML:** Exceptions are treated as constructors, similar to those used in algebraic data types. They can be raised and handled using pattern matching. An exception handler evaluates an expression and can return a value.
- **C++:** Exceptions are objects (typically instances of classes) that are thrown using `throw` and caught using `try` and `catch`. The handler generally performs statements to recover from the error.

*ML functional*
```
exception DivisionByZero;

fun divide (x, y) =
    if y = 0 then
        raise DivisionByZero
    else
        x div y;

val result =
    divide (10, 0)
    handle DivisionByZero => 0;
```

*C++ imperative*
```
#include <iostream>
using namespace std;

int divide(int x, int y) {
    if (y == 0) {
        throw "Division by zero";
    }

    return x / y;
}

int main() {
    try {
        int result = divide(10, 0);
        cout << result;
    }
    catch (const char* error) {
        cout << error;
    }
}
```

## 13. What are private types in Ada?
**Private types in Ada** allow programmers to hide a type's internal representation by placing its definition in the private section of a package. The public section only declares the type and provides operations that other parts of the program can use. This supports data hiding and encapsulation by preventing outside code from directly accessing the type's internal structure.