Chapter 7 (7.0-7.2):  
General concepts:  
- Polymorphism  
-  “Algebraic data types” (e.g., F#) vs. “Class-based types” (e.g., Java).  
-  (Types in OCaml/F#/etc. vs. Java/C#/C++/etc.)  

Check Your Understanding Questions:  
p311-312 1, 2, 8, 9 ([[#Section 1]])
p331 13, 17, 21, 23  ([[# Section 2]])
p342 29 (# Section 3)

# Section 1
## 1. What purpose(s) do types serve in a programming language?
- Types provide explicit context for many operations
	- Types make it easy for the programmer to do operations on types without needing to specify the context
*For example, in Java*
If we have
```
int num1 = 5;
int num2 = 3;

total = num1 + num2;
```
when we perform things such as addition, the program will know that those two are integers and will not need to do any additional conversions.
- Types limit the set of operations that may be performed in a semantically valid program.
*For example, in Java*
```
int num1 = 5;
int num2 = "5";

int total = num1 + num2;
```
this cannot be done as Java is strongly typed

However, in something like JavaScript...
```
let num1 = 5;
let num2 = "5";

let total = num1 + num2;
```
this would be totally acceptable
`output: "55"`
## 2. What does it mean for a language to be strongly typed? Statically typed? Whatprevents, say, C from being strongly typed?
Relate back to the example in [[#1. What purpose(s) do types serve in a programming language?]]

**Strongly** typed
- Enforces type compatibility strictly
**Statically** typed
- Type checked before execution (in compilation)

*Not part of the question but still good to know*
**Weakly** typed
- Allows more implicit conversions (e.g. JavaScript)
**Dynamically** typed
- Type checking done during execution

So,
**Strongly** typed vs. **Weakly** typed
and,
**Statically** typed (checked) vs **Dynamically** typed (checked)

In C, you can do things like pointer arithmetic. C can also explicitly type cast, and do implicit conversions.

While Java can also supports type casting, C is generally considered more *weakly* typed having fewer runtime safeguards against "incompatible" operations.

## 8. In what ways may an enumeration type be preferable to a collection of namedconstants? In what ways may a subrange type be preferable to its base type? In what ways may a string be preferable to an array of characters?
**Enumeration Types** can be preferable because...
- Values of enumeration types are **ordered**
- An Enumeration can index arrays

**Subrange**
```
type test_score = 0..100;
workday = mon..fri; 
```

*Swift*
```
for i in 0...100 {
    print(i)
}
```
```
let workdays = 1...5
```

a **subrange** can be preferable when a certain portion of the set is needed to represent something else.

For example, *weekdays* can be a subrange representing workdays or school days but the entire range can represent a whole week.

**Strings** are just an array of *characters*. However, strings may provide additional functionality. Strings can have built-in operations such as searching, concatenating, comparing, extracting substrings, and replacing letters.

String provide convenience. Strings provide a level of abstraction so programmers won't have to worry about handling memory allocation or operation implementations.

## 9. What does it mean for a set of language features (e.g., a type system) to be orthogonal?
`
"**Orthogonality** describes how interdependently and consistently language features can be used together. A more orthogonal language has fewer special cases and restrictions when combining its features, making the languages easier to understand and use."`

For example, the use of different types in a feature like *arrays*, is more orthogonal. Since the array is not restricted to a type, it can take on many forms. It allows features to combine consistently without introducing unexpected exceptions or special rules.

Another example are *functions/methods*. This feature allows other features to be combined consistently without arbitrary restrictions

# Section 2

## 13. Explain the differences among strict and loose name equivalence.
**Strict** name equivalence
- Two types are considered equivalent only if they have the same type declaration
*in Pascal*
```
type
    Age = integer;
    Score = integer;
```
Age and Score would be considered different types despite both being based on integers. They have different names and separate declarations

**Loose** name equivalence
- Two types are considered equivalent if they originate from the same type declaration

*in Pascal*
```
type
    Age = integer;

var
    personAge: Age;
    testAge: Age;
```
Both variables use the same declared type of `Age` so they are equivalent

*in Java*
```
class Age {
    int value;
}

class Score {
    int value;
}
```

Both classes use the same field with the same type, however in Java, Age and Score in this case are different types

## 17. Under what circumstances does a type conversion require a run-time check?
A runtime check will happen when the compiler cannot determine whether the conversion is valid until a program is executing.

*in Java*
```
Object obj = "Hello";

String text = (String) obj; // Valid
```
In this case the object is actually a string

However, in the case it is not a String
```
Object obj = 25;

String text = (String) obj; // Runtime ClassCastException
```
The compiler will allow the cast because `Object` could reference a String. But Java must check the actual object's type at runtime.

In this numeric conversion done in Java
```
double value = 10.75;
int number = (int) value;
```
This doesn't require a runtime check because converting a double to an int is a defined operation.

## 21. Summarize the distinction between records and tuples in ML. How do these compare to the records of languages like C and Ada?
In Machine Language
- Record field order does not matter. Records with the same labels and corresponding values are equivalent even if the fields appear in a different order.
- Tuples are essentially records with numbered field names


## 23. Why is it easier to implement assignment than comparison for records?

Assignment is usually easier because a language can copy the contents of one record into another with the same type.

With comparison though, the language must decide how to compare every individual field. It gets more complicated when talking about nested records, arrays, pointers, etc.

# Section 3
## 29. What is the shape of an array?
Its dimensions and the number of elements in each dimension (its bounds)