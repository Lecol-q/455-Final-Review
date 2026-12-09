Chapter 11 (Functional Programming Languages)  
Check Your Understanding Questions:  
P549 1, 2, 4, 10  ([[#Section 1]])
P565 12, 14, 16  
P583 19, 21, 25, 28  
Scheme Basic Syntax: (Be able to read it more than write it.)  
o define, let, lambda, car, cdr, cons, null?, if  
o basic arithmetic and logical operations  
OCaml (F# for our purposes) Syntax for:  
o Core syntax and semantics  
o (e.g., let, if/then/else, operators, recursive functions)  
o Lambda functions (eg: fun x -> x * 2)  
o Data Types, Function types  
o (e.g., type inference)  
o (e.g., (int -> bool) -> int list -> int )  
o Algebraic Types  
o How they differ from “Class-Based” types in O-O languages.  
o Structuring and Destructuring  
o List Operations, Pattern Matching  
o (e.g., … match x with …)  
o (e.g., let f = function …


# Section 1
## 1. What mathematical formalism underlies logic programming?
The mathematical formalism underlying logic programming is **predicate logic (first-order logic)**.

Logic programming represents knowledge using facts and rules, then uses logical inference to derive conclusions and answer queries.

## 2. What is a Horn clause?
A **Horn clause** is a logical statement containing at most one positive (unnegated) literal. It consists of facts or rules that can be used for logical inference in logic programming.

## 4. What is a unification? Why is it important in logic programming?
**Unification** is the process of finding substitutions for variables that make two logical expressions identical.

It is important in logic programming because it allows the system to match facts and rules with queries, determine whether conditions are satisfied, and infer new information.

## 10. Describe three ways in which Prolog programs can depart from a pure logic programming model.

1. **Use of the cut operator (**`!`**):** Allows programmers to control the execution of a program by preventing Prolog from backtracking. This introduces procedural control into logic programming.

2. **Use of input/output operations:** Prolog supports operations such as reading input and printing output, which introduce side effects rather than relying solely on logical relationships.

3. **Use of the fail predicate:** Forces a goal to fail, triggering backtracking. This allows programmers to manipulate the execution process rather than relying entirely on logical inference.

# Section 2
## 12. Summarize Prolog’s facilities for database manipulation. Be sure to mention assert, retract, and clause.
Prolog provides database manipulation facilities that allow programs to dynamically add, remove, and examine facts and rules during execution.

1. `assert`**:** Adds new facts or rules to the database.
    
2. `retract`**:** Removes existing facts or rules from the database.
    
3. `clause`**:** Examines the database to determine whether a particular rule or fact exists and retrieves its body if applicable.

## 14. What is the closed world assumption? What problems does it cause for logic programming?

The **closed world assumption** states that anything that cannot be proven true from the facts and rules in a Prolog database is assumed to be false.

**Problems it causes:**

- The database may be incomplete, meaning something could be true in reality but simply not recorded.
    
- Prolog may incorrectly treat unknown information as false.
    
- This can lead to incorrect conclusions when working with incomplete or changing information.

# Section 2
## 12. What is quasiparallelism?
**Quasiparallelism** is the appearance of parallel execution in logic programming, where multiple goals or clauses may be considered for execution independently, even though the language may actually execute them sequentially.

## 14. What is busy-waiting ? What is its principal alternative?
**Busy-waiting** is when a program repeatedly checks a condition in a loop until it becomes true, continuously using CPU resources while waiting.

Its principal alternative is **blocking (or suspension)**, where the program pauses execution until the condition is satisfied, allowing the CPU to perform other tasks.

## 16. Why don’t message-passing programs require explicit synchronization mechanisms?
Message-passing programs generally don't require explicit synchronization mechanisms because processes communicate by sending and receiving messages rather than directly sharing memory.

The message-passing system handles the coordination between processes, ensuring that communication occurs through the appropriate send and receive operations.

