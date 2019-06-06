# Introduction
**This note is written by Hard-To-Name (Email: leuchteintraum@gmail.com) and references to several online sources which are mentioned below. Inspired by the book *Introduction to the Theory of Computation.***

***

# Table of Contents
* [Basic Concepts](#Basics)
* [Finite Automata (DFA, NFA, NFA-ε)](#FiniteAutomata)
* [Regular Expression and Languages](#Regex)
* [Context Free Languages, Parse Trees, and Pushdown Automaton](#CFL)
* [Turing Machines (Countability, Computability, Recursive Languages)](#TM)
* [P versus NP (P, NP, NP-Complete, NP-Hard)](#PNP)

***
<a name="Basics"></a>
## Basic Concepts

### 1. Sets, Sequences, and Tuples

#### Set
A group of objects represented as a unit. The objects in a set are called its **elements** or **members**. Denoted by {}.

#### Subset
A is a subset of B if Every member of A also is a member of B. Denoted by A ⊆ B.

#### Proper Subset
A is a proper subset of B if A is a subset of B and not equal to B.

#### Sequence
A list of objects in some order. Denoted by ().

#### Tuple
A finite sequence. A sequence with k elements is a k-tuple.

#### Power Set
The power set of A is the set of all subsets of A (e.g. if A is the set {0, 1}, the power set of A is the set { ∅, {0}, {1}, {0, 1}}).

#### Cartesian Product (also called cross product)
The set of all ordered pairs wherein the first element is a member of A and the second element is a member of B. Denoted by A × B.

### 2. Functions and Relations

#### Function (also called mapping)
An object that sets up an input-output relationship.

#### Domain
The set of possible inputs to the function is called its domain.

#### Range
The outputs of the function come from a set that is called its range.

#### Onto
A function that does use all the elements of the range is said to be **onto** the range.

#### Arguments
When the domain of a function f is A1 × ... × Ak for some sets A1, ..., Ak, the input to f is a k-tuple (a1, a2, ..., ak) and we call the ai the **arguments** to f. A function with k arguments is called a **k-ary function**, and k is called the **arity** of the function. If k is 1, f has a single argument and f is called a **unary function**. If k is 2, f is a **binary function**. Certain familiar binary functions are written in a special **infix notation**, with the symbol for the function placed between its two arguments, rather than in **prefix notation**, with the symbol preceding. [Page 8, Introduction to the Theory of Computation, Third Edition]

#### Predicate / Property
A function whose range is {TRUE, FALSE}, usually called **relation**.

### 3. Equivalence Relation
A special type of binary relation that captures the notion of two objects being equal in some feature. An equivalence relation R satisfies the three conditions below.

#### Reflexive
If for every x, then xRx.

#### Symmetric
If for every x and y, then xRy implies yRx.

#### Transitive
For every x, y, z, if xRy and yRz, then xRz.

### 4. Operations

Operations include negation, conjunction, disjunction, exclusive or, equality, implication.

### 5. Types of Proofs

#### Proof by Construction
Many theorems state that a particular type of object exists. Proof by construction is to prove such kind of theorem by demonstrating how to construct the object.

#### Proof by Contradiction
Proof by contradiction assumes that the theorem is false and then show that this assumption leads to an obviously false consequence.

#### Proof by Induction
Proof by induction usually shows that all elements of an infinite set have a specified property, by first verifying a base case, then expanding the verified range step by step. (Thought: similar to loop invariant)

***

<a name="FiniteAutomata"></a>
## Finite Automata (DFA, NFA, NFA-ε)

### 1. Definition

#### Finite Automation (FA)
A simple idealized machine used to recognize patterns within input taken from some character set (or alphabet) C. The job of an FA is to accept or reject an input depending on whether the pattern defined by the FA occurs in the input.  
  
A finite automation consists of:  
* A finite set of states
* a unique start state
* a set of final states (also called accepting states)
* a set of transitions from one state to another, taking the current state and the current input character as parameters

#### Deterministic Finite Automation (DFA)
A finite automation that accepts or rejects strings of symbols and only produces a unique computation of the automation for each input string (e.g. the transition function of a particular state and a particular input character leads to exactly one state).  
  
A deterministic finite automation consists of:  
* a finite set of states Q
* a finite set of input symbols called the alphabet Σ
* a transition function δ: Q × Σ -> Q
* a initial or start state q0 ∈ Q
* a set of final states F ⊆ Q

#### Non-deterministic Finite Automation (NFA)
NFA and DFA are the same except that in a non-deterministic machine, several choices may exist for the next state at any point (e.g. the transition function of a particular state and a particular input character may leads to 0 or more states. When a transition function that leads to 0 states is taken, the input will be rejected).

#### Non-deterministic Finite Automation with empty string (NFA-ε)
NFA and NFA-ε are  the same except that NFA-ε can take an empty string ε as input character (e.g. when a transition function takes ε as parameter, the current state and the next state mapped by the transition function are interchangeable).

### 2. Relation

In respect to the freedom of expression, NFA-ε > NFA > DFA; however, all of them are interchangeable and recognize [regular languages](#Regex).

#### DFA and NFA are interchangeable

(1) Proof  
We prove the equivalence of DNA and NFA by subset construction, which is the same process as the method mentioned below. The number of states of the corresponding DFA can be exponential in the number of states of the NFA.  
  
(2) Method to convert NFA to DFA  
Suppose we already have an NFA table describing the set of target states that each state can transit to, given the input character. Then we make all sets of target states as additional states (each set as a state), and connect both existing and additional states following the NFA table.  
[A Nice Visualization](https://youtu.be/--CSVsFIDng)

#### NFA and NFA-ε are interchangeable

(1) Proof  
Every NFA is an NFA-ε with no null transitions; And every NFA-ε can be converted to NFA by the method mentioned below.  
  
(2) Method to convert NFA-ε to NFA  
First, mark all the states that can reach any final state as final states; Second, for every null transition from one state to another (e.g. p to q), add all incoming transitions that has p as target to q; Third remove the null transition in the second step.  
[A Nice Visualization](https://youtu.be/WSGcmaHNBFM)

### 3. Other Construction Methods

#### Complement

#### Cross Product

#### State Minimization

### 4. Application

***

Credit to:  
https://www.cs.rochester.edu/u/nelson/courses/csc_173/fa/fa.html  
https://en.wikipedia.org/wiki/Deterministic_finite_automaton  
https://www.quora.com/How-is-e-NFA-converted-into-NFA-in-automata  
https://youtu.be/--CSVsFIDng  
https://youtu.be/WSGcmaHNBFM  
https://www.quora.com/How-is-e-NFA-converted-into-NFA-in-automata  

***

<a name="Regex"></a>
## Regular Expression and Languages

### 1. Definition
**Regular expressions** are an algebraic way to describe languages, and describe exactly the **regular languages**. If ```E``` is a regular expression, then ```L(E)``` is the language it defines.  
DFA, NFA, NFA-ε accept exactly the **regular languages**.  
  
Regular expressions over alphabet Σ are formally defined by:  
* Ф is a regular expression that denotes the empty set
* ε is a regular expression that denotes the set only containing the empty string
* If c ∈ Σ, then c is a regular expression
* If p and q are regular expressions denoting sets L(p) and L(q), then their unions, concatenations, Kleene stars are also regular expressions

### 2. Decision Property
A decision property for a class of languages is an algorithm that takes a formal description of a language (e.g. DFA) and tells whether or not some property holds.  
  
Let L and M be regular languages.

#### Equivalence
We prove the equivalence of L and M by constructing the product DFA from DFA's for L and M (e.g. DFA_L, DFA_M). Suppose DFA_L has a set of states Q; DFA_M has a set of states R. Then the product DFA has a set of states Q × R (i.e. pairs[q, r] with q in Q, r in R. Construction methods mentioned in the [previous section](#FiniteAutomata)).  
We make the final states of the product DFA be those states [q, r] such that exactly one of q and r is a final state of its own DFA. Thus the product accepts an input if and only if it is in exactly one of L and M (if there is an input that is only accepted by one of L and M, then L and M are not equivalent). One acceptation means NOT equivalence.

#### Containment
We prove that M contains L in similar way to the proof of equivalence, we make the final states of the product DFA be those states [q, r] such that q is a final state but r is not. One acceptation means NOT Containment.

### 3. Closure Property
A closure property for a class of languages says that given languages in the class, an operator (e.g. Union) produces another language in the same class.  
  
Let L and M be regular languages. Then the following languages are all regular.

#### Union ```L ∪ M```
Proof: TBC

#### Intersection ```L ∩ M```
Proof: TBC

#### Complement ```L^c``` or ```M^c```
Proof: TBC

#### Difference ```L - M```
Proof: TBC

#### Reversal ```L^R = {w^R : w ∈ L}```
Proof: TBC

#### Closure ```L*```
Proof: TBC

#### Concatenation ```L . M```
Proof: TBC

#### Homomorphism ```h(L) = {h(w) : w ∈ L, h is a homom. }```
Proof: TBC

#### Inverse Homomorphism
Proof: TBC

### 4. Non-Regular Languages

#### Infiniteness Test

#### Pumping Lemma
If A is a regular language, then there is a number p (the pumping length) where if s is any string in A of length at least p, then s may be divided into three pieces, s = xyz, satisfying the following conditions:  
  
1. for each i ≥ 0, xy^iz ∈ A  
2. |y| > 0  
3. |xy| ≤ p  

#### Myhill–Nerode theorem

***

Credit to:

http://www.cs.ucr.edu/~jiang/cs150/slides4week4_Properties+MinDFA.pdf  
https://en.wikipedia.org/wiki/Union_of_two_regular_languages

***

<a name="CFL"></a>
## Context Free Languages, Parse Trees, and Pushdown Automaton

### 1. Definition

#### Context Free Grammar (CFG)
A grammar consists of a collection of **substitution rules**, also called **productions**. Each rule appears as a line in the grammar, comprising a symbol and a string separated by an arrow. The symbol is called a **variable**. The string consists of variables and other symbols called **terminals**. [Page 102, Introduction to the Theory of Computation, Third Edition]  
  
A context-free grammar is a 4-tuple (V, Σ, R, S), where:  
(1) V is a finite set called the variables;  
(2) Σ is a finite set, disjoint from V , called the terminals;  
(3) R is a finite set of rules, with each rule being a variable and a string of variables and terminals;  
(4) S ∈ V is the start variable.

#### Parse Tree
Parse trees are trees labeled by symbols of a particular CFG, with:  
(1) Leaves labeled by a terminal or ε;  
(2) Interior nodes labeled by a variable;  
(3) Root labeled by the start symbol.

#### Chomsky Normal Form
A CFG G is said to be in Chomsky normal form if all of its production rules are of the form:
* A -> BC
* A -> a
* S -> ε
where A, B, and C are non-terminal symbols, a is a terminal symbol, S is the start symbol, and ε denotes the empty string.  
  
***Steps to convert CFG to CNF:***  
(1) Add new start variable  
(2) Remove ε-rules  
(3) Remove unit rules  
(4) Add extra variables to obtain the proper form

#### Pushdown Automaton

### 2. Derivations

#### Leftmost Derivation
Example: In the language of balanced parentheses ```S -> SS | (S) | ()```. One possible leftmost derivation is ```S =>lm SS =>lm (S)S =>lm (())S =>lm (())()```.

#### Rightmost Derivation
Example: In the language of balanced parentheses ```S -> SS | (S) | ()```. One possible rightmost derivation is ```S =>rm SS =>rm S() =>rm (S)() =>rm (())()```.

### 3. Ambiguity

#### Definition
A string w is derived **ambiguously** in context-free grammar G if it has two or more different leftmost derivations.  
Grammar G is **ambiguous** if it generates some string ambiguously.  
Languages that can be generated only by ambiguous grammars are called **inherently ambiguous**.

#### Proof

### 4. LL Grammar

#### Definition

An **LL grammar** is a context-free grammar that can be parsed by an LL parser, which parses the input from ```left to right```, and constructs a ```leftmost derivation``` of the sentence (hence LL, compared with LR parser that constructs a rightmost derivation).  
  
An **LL(k) parser** uses k tokens of lookahead when parsing a sentence (e.g. the parser knows which production rule to apply by looking at the next k input symbols).

### 5. Non-Context-Free Languages

#### Pumping Lemma
If A is a context-free language, then there is a number p (the pumping length) where, if s is any string in A of length at least p, then s may be divided into five pieces s = uvxyz satisfying the conditions:  
  
1. for each i ≥ 0, uv^ixy^iz ∈ A  
2. |vy| > 0  
3. |vxy| ≤ p  

### 6. Relation

(1) For every parse tree, there is a unique leftmost derivation and a unique rightmost derivation.  
  
(2) A CFG is ambiguous if there is a string in the language that is the yield of two or more parse trees.  
  
(3) The set of LL(k) languages is properly contained in that of LL(k+1) languages, for each k≥0.  
  
(4) LL(1) languages are never ambiguous.  

(5) The LL(k) parser is a **deterministic pushdown automaton** with the ability to peek on the next k input symbols without reading.

***

Credit to:  
https://en.wikipedia.org/wiki/LL_grammar  
https://en.wikipedia.org/wiki/LL_parser  

***

<a name="TM"></a>
## Turing Machines (Countability, Computability, Recursive Languages)

### 1. Definition

#### Turing Machine
A Turing machine is a mathematical model of computation that defines an abstract machine, which manipulates symbols on a strip of tape according to a table of rules. Despite the model's simplicity, given any computer algorithm, a Turing machine capable of simulating that algorithm's logic can be constructed.  

A TM is described by:
* A finite set of states (Q, typically).
* An input alphabet (Σ, typically).
* A tape alphabet (Γ, typically; contains Σ).
* A transition function (δ, typically).
* A start state (q0, in Q, typically).
* A blank symbol (B, in Γ-Σ, typically).
* A set of final states (F ⊆ Q, typically).
  
All tape except for the input is blank initially.  
  
An **algorithm** (also called **total Turing machine**) is a TM that is guaranteed to halt whether or not it accepts.

#### Countability
A countable set is a set with the same cardinality (number of elements) as some subset of the set of natural numbers.  
  
* Any set X with cardinality less than that of the natural numbers, or | X | < | N |, is said to be a **finite set**.
* Any set X that has the same cardinality as the set of the natural numbers, or | X | = | N |, is said to be a **countably infinite set**.
* Any set X with cardinality greater than that of the natural numbers, or | X | > | N |, is said to be **uncountable**.

#### Computability
Computability is the ability to solve a problem in an effective manner, closely linked to the existence of an algorithm to solve the problem.

#### Decidable vs. Recognizable
A language is **decidable** if there exists a method - any method at all - to determine whether a given word belongs to that language or not.  
  
A language is **recognizable** if there is a Turing Machine which will halt and accept only the strings in that language and for strings not in the language, the TM either rejects, or does not halt at all.  
  
If L is **recognizable**, then the complement of L is **recognizable** if and only if L is also **decidable**.

#### Recursive Language (also called decidable language)
A language is **recursive** if it is a recursive subset of the set of all possible finite sequences over the alphabet of the language. If there exists an **algorithm** that, when given a finite sequence of symbols as input, accepts it if it belongs to the language and rejects it otherwise, then the language is recursive.

#### Recursively Enumerable Language (also called recognizable language)
A language is **recursively enumerable** if it is a recursively enumerable subset in the set of all possible words over the alphabet of the language, i.e., if there exists a Turing machine which will enumerate all valid strings of the language.

### 2. Types of Turing Machine
* All types of Turing machines are equivalent and have the same computational power.

#### Multi-Tape Turing Machine
A multi-tape Turing machine is like an ordinary Turing machine with several tapes. Each tape has its own head for reading and writing. Initially the input appears on tape 1, and the others start out blank. The transition function is changed to allow for reading, writing, and moving the heads on some or all of the tapes simultaneously. [Page 176, Introduction to the Theory of Computation, Third Edition]  
  
Formally, it is δ : Q × Γ^k -> Q × Γ^k × {L, R, S}^k  
where k is the number of tapes.

#### Non-Deterministic Turing Machine
At any point in a computation, the non-deterministic Turing machine may proceed according to several possibilities. Its transition function has the form δ : Q × Γ -> P(Q × Γ × {L, R})

#### Semi-Infinite Tape Turing Machine
A Turing Machine with a semi-infinite tape has includes a left end but doesn't include a right end. It is the simplest representation of Turing machines.

#### Universal Turing Machine
A universal Turing machine is a Turing machine that can simulate an arbitrary Turing machine on arbitrary input.

### 3. Relation

* Regular Languages ⊂ Context-Free Languages ⊂ Decidable Languages ⊂ Recognizable Languages

#### Rice's Theorem
All non-trivial, semantic properties of programs are undecidable. A property is non-trivial if it is neither true for every computable function, nor false for every computable function.

#### The Halting Problem
The Halting problem is to determine, from a description of an arbitrary computer program and an input, whether the program will finish running (i.e., halt) or continue to run forever.

#### UTM Theorem
UTM theorem affirms the existence of a computable universal function, which is capable of calculating any other computable function. (The universal function is an abstract version of the universal Turing machine)

#### Cantor's Diagonal Argument
Cantor's Diagonal Argument mathematical proves that there are uncountable sets which cannot be put into one-to-one correspondence with the infinite set of natural numbers.  

#### Entscheidungsproblem
The problem asks for an algorithm that takes as input a statement of a first-order logic (possibly with a finite number of axioms beyond the usual axioms of first-order logic) and answers "Yes" or "No" according to whether the statement is universally valid, i.e., valid in every structure satisfying the axioms.

#### Church–Turing Thesis
Church–Turing Thesis states that a function on the natural numbers is computable by a human being following an algorithm, ignoring resource limitations, if and only if it is computable by a Turing machine. (Also not every language has an algorithm. That is, not every language can be effectively computed)

### 4. Turing Reduction

#### Definition
(1) Turing Reduction  
A way of converting one problem into another problem such that a solution to the second problem can be used to solve the first problem. We say the first problem **reduces** to the second problem.  
Formally, A is **Turing reducible** to B if there is an oracle machine that computes the characteristic 
function of A when run with oracle B.  
(Oracle Machine: a Turing machine connected to an oracle, which is an entity capable of solving some problem)  
(Characteristic Function: a function of A defined on a set X that indicates membership of an element in a subset 
A of X, having the value 1 for all elements of A and the value 0 for all elements of X not in A)  
  
(2) Turing Equivalence  
Set A and set B are **Turing equivalent** if both A can be reduced to B and B can be reduced to A.  
  
(3) Turing Degree  
The **Turing degree** of a set of natural numbers measures the level of algorithmic unsolvability of the set. 
Two sets are Turing equivalent if they have the same level of unsolvability.  
  
(4) Turing Hard / Turing Complete  
Given a set X ⊆ P(N), a set A ⊆ N is called **Turing hard** for X if all elements in X can be reduced to A. If 
additionally A ⊆ X, A is **Turing complete**.

***

Credit to:  
https://en.wikipedia.org/wiki/Countable_set  
https://math.stackexchange.com/questions/25802/recognizable-vs-decidable  
http://kilby.stanford.edu/~rvg/154/handouts/decidability.html  
https://en.wikipedia.org/wiki/Recursively_enumerable_language  
https://en.wikipedia.org/wiki/Cardinality  
https://en.wikipedia.org/wiki/Cantor%27s_diagonal_argument  
https://en.wikipedia.org/wiki/Entscheidungsproblem  
https://en.wikipedia.org/wiki/Church%E2%80%93Turing_thesis  
https://en.wikipedia.org/wiki/Computability  
https://en.wikipedia.org/wiki/Turing_machine  
https://en.wikipedia.org/wiki/Rice%27s_theorem  
https://en.wikipedia.org/wiki/Halting_problem  
https://en.wikipedia.org/wiki/Turing_reduction  
https://courses.engr.illinois.edu/cs373/fa2013/Lectures/lec23.pdf  

***

<a name="PNP"></a>
## P versus NP (P, NP, NP-Complete, NP-Hard)

### 1. Definition

#### Big-O Notation (also called Asymptotic Notation)
Say that f(n) = O(g(n)) if positive integers c and n0 exist such that for every integer n ≥ n0, f(n) ≤ c * g(n). g(n) is an **asymptotic upper bound** for f(n).

#### P (Polynomial)
A problem is polynomial if it can be solved by a deterministic single-tape Turing machine in polynomial time (measured by the number of steps).

* All reasonable deterministic computational models are polynomially equivalent.
* Exponential time algorithms typically arise from brute-force search.
* P roughly corresponds to the class of problems that are realistically solvable on a computer.
  
Sample languages in P: pairs of numbers that are relatively prime, context free language

#### NP (Non-deterministic Polynomial)
A problem is non-deterministic polynomial if it can be solved by a non-deterministic Turing machine in polynomial time. NP is the class of languages that have polynomial time verifiers.

* **NP-Complete**: A problem is NP-complete if the problem belongs to NP and every problem in NP can be reduced to it.
* **NP-Hard**: A problem is NP-hard if every problem in NP can be reduced to it (but not proved to be in NP).
* Polynomial Verifiability: verifying the existence of element(s) in the language.
  
Sample languages in NP: Hamiltonian path, composites, SAT problems

### 2. Proofs of P, NP, NP-Complete

#### Prove {<x, y> | x and y are relatively prime} ∈ P
There exists a polynomial time algorithm called the Euclidean algorithm that solves the problem: 
``` 
E = "On input <x, y>, where x and y are natural numbers in binary:
     1. Repeat until y = 0:
     2.     Assign x <- x mod y
     3.     Exchange x and y
     4. Output x."

R = "On input <x, y>, where x and y are natural numbers in binary:
     1. Run E on <x, y>
     2. If the result is 1, accept. Otherwise, reject."
```
Algorithm R solves the language using E as a subroutine. The worst case execution times of step 2 & 3 of E is 2log(x), which is O(n) regarding to binary representations of x and y. Thus R is also polynomial.

#### Prove {<G, k> | G is an undirected graph with a k-clique} ∈ NP

(1) Prove the language has a polynomial time verifier:
```
V = "On input <<G, k>, c>:
     1. Test whether c is a subgraph with k nodes in G
     2. Test whether G contains all edges connecting nodes in c
     3. If both pass, accept; otherwise, reject."
```

(2) Prove the language is decided by a non-deterministic polynomial time Turing machine:
```
N = "On input <G, k>, where G is a graph:
     1. Nondeterministically select a subset c of k nodes of G
     2. Test whether G contains all edges connecting nodes in c
     3. If yes, accept; otherwise, reject."
```

#### Prove Hamiltonian path ∈ NP-Complete
First, Hamiltonian path can be found by checking each permutation of vertices and is thus NP-Complete. Then we can reduce known NP-Complete language 3CNF-SAT to Hamiltonian path to show that Hamiltonian path is also NP-Complete. The reduction is shown [here](https://opendsa-server.cs.vt.edu/ODSA/Books/Everything/html/threeSAT_to_hamiltonianCycle.html).

* **Method to Prove NP-Hard: Given some input X for a known NP-complete problem, create some input Y for your problem, such that X is in the known NP-complete problem if and only if Y is in your problem. The function f : X -> Y must run in polynomial time.**

***
Credit to:  
https://opendsa-server.cs.vt.edu/ODSA/Books/Everything/html/threeSAT_to_hamiltonianCycle.html  
https://stackoverflow.com/questions/4294270/how-to-prove-that-a-problem-is-np-complete  