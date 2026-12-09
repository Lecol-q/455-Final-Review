Chapter 6 (Small overlap with the midterm. Plus, you should know MUCH of this from previous  
courses!) 

General Concepts:  
	• Types of control flow?  
	• Precedence and Associativity  
	• Assignment (“References and Values”, Boxing, Orthogonality)  
	• Constructors, Initialization  
	• Structured vs. Unstructured flow  
	• Applicative vs Normal Order Evaluation (and lazy evaluation)  
	• Short Circuit Evaluation (A form of lazy evaluation)  
	• Iteration (and iterators) vs. Recursion (and Tail Recursion)  
	• Recursion / Tail Recursion  
	• l-value vs. r-value  

Check Your Understanding Questions:  
p237 1, 2, 5, 7, 8, 10 ([[#Section 1]])
p245 17, 18            ([[#Section 2]])
P261 21, 23            ([[#Section 3]])
P276 35, 37            ([[#Section 4]])
P284 39, 40, 41        ([[#Section 5]])

# Section 1

## 1. Name eight major categories of control-flow mechanisms.
- Sequencing
- Selection
- Iteration
- Procedural Abstraction
- Recursion
- Concurrency
- Exception Handling & Speculation
- Nondeterminism

## 2. What distinguishes operators from other sorts of functions?
- Operators differ from other functions because they are built-in functions

## 5. What does it mean for an expression to be referentially transparent?
- They produce no side effects. If an expression yields a certain value at one point, it will always yield the same value at any point. Other languages may cause variables to change at certain points

## 7. What is an l-value? An r-value?
- l-value is an expression that can be referenced in memory(location), and potentially modifiable
- r-value is the value

```
*"...expressions that denote locations are referred to as l-values. Expressions that denote by value(possibly the value stored in a location) are referred to as r-values"*
```


## 8. Why is the distinction between mutable and immutable values important in the implementation of a language with a reference model of variables?.
- We cannot distinguish copies of the same value because they are immutable

## 10. What does it mean for a language to be expression-oriented?
- Expression can become statements
- Expression can be 

# Section 2
## 17. Why do most languages leave unspecified the order in which the arguments of an operator or function are evaluated?
- For code improvement and efficiency

## 18. What is short-circuit Boolean evaluation? Why is it useful?
- Useful for speed
- Semantics
*For example, in C*
```
p = my_list; while (p && p->key != val) p = p->next;
```
if p is not null, then it can access the key
if p is null, then the second part gets skipped.

Has a better flow

*in Pascal*
```
p := my_list; while (p <> nil) and (pˆ.key <> val) do (* ouch! *) p := pˆ.next;
```
Since Pascal is does not have short circuit evaluation

`p` can end up dereferencing a null value.

# Section 3
## 21. What are continuations? What other language features do they subsume?
- In low-level terms
	- a continuation consists of a code address and referencing environment to be restored when jumping to that address.
- In high-level terms
	- a continuation captures a context in which execution might continue

*Continuations can be used to implement*
- Gotos
- Midloop exits
- Multilevel returns
- Exceptions
- Iterators
- Call-by-name parameters
- Coroutines
- Returning from a subroutine

## 23. Explain why it may sometimes be useful for a function to have side effects.

*In a pseudo-random number generator. We need its side affect so we can return a different value everytime.*

# Section 4

## 35. Cite two advantages of iterator objects over the use of programming conventions in a language like C.
- Iterator objects encapsulate traversal state, eliminating the need for programmers to manually manage traversal using pointers and programming conventions
- Multiple iterator objects can independently traverse the same collection because each maintains its own traversal state


## 37. Give an example in which a midtest loop results in more elegant code than does a pretest or post-test loop.
A midtest loop is useful when a conditional needs initial processing. For example, 

```
loop
    read(input)
    if valid(input) then exit
    print("Invalid input, try again")
end loop
```

A loop may need to read input first and to be checked if it is valid before continuing.

# Section 5
## 39. Explain the difference between applicative and normal order evaluation of expressions. Under what circumstances is each desirable?
- Applicative-order evaluation
	- When a condition needs to be checked before entering a subroutine
	- Desirable for clarity, efficiency, and predictable behavior
- Normal-order evaluation
	- Checked only when needed
	- Can be used in short-circuit evaluation
	- Desirable for when arguments may not be needed, can avoid unnecessary computations and runtime error

## 40. What is lazy evaluation? What are promises? What is memoization?
- Lazy evaluation
	- An implementation of normal-order evaluation that delays evaluating an expression until its value is actually needed
- Promises
	- A delayed expression
	- Uses memoization to keep track of which promises have been evaluated
- Memoization is the mechanism used to remember the results of previously evaluated expressions

## 41. Give two reasons why lazy evaluation may be desirable.
- Faster code
	- Once an expression is evaluated, its result is stored and reused if needed again, preventing repeated calculations
- Offloads necessary work
	- Expressions are only evaluated when their values are needed. If an argument is never used, the program doesn't waste time evaluating it
