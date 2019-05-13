# Introduction
**This note is written by Hard-To-Name (Email: leuchteintraum@gmail.com) and references to several online sources which are mentioned below. Inspired by the book *Probabilistic Graphical Models: Principles and Techniques*.**

***

# Table of Contents
* [Basic Concepts](#Basics)
* [Independencies in Graphs](#Independencies)
* [Parameterization](#Parameterization)
* [Bayesian Networks to Markov Networks](#BNtoMN)

***

<a name="Basics"></a>
## Basic Concepts

### 1. Distribution

#### Joint Probability Distribution
If X and Y are discrete random variables, the function given by
f (x, y) = P(X = x, Y = y) for each pair of values (x, y) within the
range of X is called the joint probability distribution of X and Y.

#### Joint Cumulative Distribution
If X and Y are a discrete random variables, the function given by:  
F(x, y) = P(X ≤ x, Y ≤ y) = Σ_{s≤x} Σ_{t≤y} f (s,t) for − ∞ < x, y < ∞  
where f (s,t) is the value of the joint probability distribution of X and Y
at (s,t), is the joint cumulative distribution of X and Y.

#### Marginal Distribution
If X and Y are discrete random variables and f (x, y) is the value of
their joint probability distribution at (x, y), the functions given by:  
g(x) = Σ_y f (x, y) and h(y) = Σ_x f (x, y)  
are the marginal distributions of X and Y , respectively.

#### Conditional Distribution
If f (x, y) is the value of the joint probability distribution of the
discrete random variables X and Y at (x, y) and h(y) is the value
of the marginal distributions of Y at y, and g(x) is the value of
the marginal distributions of X at x, then:  
f(x|y) = f(x, y)/h(y)  
w(y|x) = f(x, y)/g(x)  
are the conditional distributions of X given Y = y, and of Y given
X = x, respectively (for h(y) ≠ 0 and g(x) ≠ 0).

***

Credit to:  
http://www.inf.ed.ac.uk/teaching/courses/cfcs1/lectures/joint.pdf  

***

<a name="Independencies"></a>
## Independencies in Graphs

***

<a name="Parameterization"></a>
## Parameterization

***

<a name="BNtoMN"></a>
## Bayesian Networks to Markov Networks