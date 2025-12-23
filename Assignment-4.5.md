# Symbolic Mathematical Expressions in Python

This assignment guides you through building a symbolic math engine in Python. The goal is to represent mathematical expressions as trees, evaluate them, substitute variables, and prepare for later extensions such as differentiation and simplification.

The emphasis here is on clarity, clean Pythonic design, and understanding the behavior of each component.

---

## 1. Overview

A mathematical expression can be built from:

* **Numbers**
* **Variables**
* **Unary operations** (operations applied to one expression)
* **Binary operations** (operations applied to two expressions)

The expression structure will be represented as an object tree. Each node in the tree is an expression object.

Your final system should:

* Represent expressions symbolically
* Evaluate them with given variable assignments
* Replace variables with other expressions
* List all variables that appear in the expression

---

## 2. The Expression Interface

Below is a minimal illustration showing **how the interface behaves** once implemented.

### Usage example

```python
# x + 2
a = Var("x")
b = Num(2.0)
expr = Add(a, b)

print(expr)               # (x + 2.0)
print(expr.variables())   # {'x'}
print(expr.evaluate({"x": 5}))   # 7.0

assigned = expr.assign("x", Num(10))
print(assigned)           # (10.0 + 2.0)
```

This demonstrates the four core behaviors: printing, collecting variables, evaluating, and symbolic assignment.

You will define an abstract base class `Expression` that defines the behavior shared by all expressions.

### Every expression must support:

**evaluate(env)**
Computes the numerical value of the expression.

* `env` is a dictionary that maps variable names to numeric values.
* If an expression contains a variable not present in `env`, raise an exception.

**variables()**
Returns all variable names that appear inside the expression.

**assign(var, expr)**
Produces a *new* expression where occurrences of the variable `var` are replaced by the expression `expr`.

****str**()**
Provides a readable string representation of the expression.

This interface ensures that all expression classes behave consistently.

---

## 3. Base Classes for Code Reuse

Here is how `UnaryOp` and `BinaryOp` reduce repeated logic.

### Structure example

```python
class UnaryOp(Expression):
    def __init__(self, expr):
        ...

    def variables(self):
        return ...

    def assign(self, var, repl):
        return ...


class BinaryOp(Expression):
    def __init__(self, left, right):
        ...

    def variables(self):
        return ...

    def assign(self, var, repl):
        return ...
```

### Subclasses using the base classes

```python
class Neg(UnaryOp):
    def evaluate(self, env=None):
        ...

    def __str__(self):
        return ...


class Add(BinaryOp):
    def evaluate(self, env=None):
        ...

    def __str__(self):
        return ...
```

### Usage

```python
x = Var("x")
expr = Neg(Add(x, Num(3)))
print(expr)                   # (-(x + 3.0))
print(expr.evaluate({"x": 2}))   # -5.0
```

These examples illustrate how simple it becomes to build new operators once the shared logic is extracted into the base classes.

To avoid duplicating logic, you will create abstract helper classes.

### UnaryOp

Used for operations with a single inner expression, such as `Sin`, `Cos`, and `Neg`.

* It automatically handles

  * variable collection
  * assignment propagation

### BinaryOp

Used for operations with two expressions, such as `Add`, `Mul`, `Div`, `Pow`, and `Log`.

* It automatically handles

  * collecting variables from both sides
  * applying assignments to both sides

These classes help keep your code clean and reduce duplication.

---

## 4. Leaf Expressions

### Num

Represents a numeric constant.

* Contains no variables.
* Always evaluates to its numeric value.
* Assignment does nothing because numbers contain no variables.

### Var

Represents a variable.

* Evaluates using the value supplied in the environment.
* If the variable is missing from the environment, evaluation should fail.
* Assignment replaces the variable with a given expression.

---

## 5. Unary Expressions

Unary expressions include:

* **Sin(expr)**
* **Cos(expr)**
* **Neg(expr)**

Each unary expression:

* Inherits from `UnaryOp`
* Implements its own evaluation logic

Examples of operations:

* `Sin` applies Python's `math.sin`
* `Cos` applies Python's `math.cos`
* `Neg` negates the evaluation result

---

## 6. Binary Expressions

Binary expressions include:

* **Add(left, right)**
* **Sub(left, right)**
* **Mul(left, right)**
* **Div(left, right)**
* **Pow(left, right)**
* **Log(base, expr)**

Each binary expression:

* Inherits from `BinaryOp`
* Implements its own evaluation logic

The `Log` expression computes the logarithm of the inner expression in the given base.

---

## 7. Writing Your Own Expressions

Here is the progression to build confidence while implementing:

### Step 1: Start with the simplest

Implement:

* `Num`
* `Var`
* `Add`

Verify that:

* You can print expressions
* You can compute their variables
* They evaluate correctly

### Step 2: Add subtraction and multiplication

Extend your engine with:

* `Sub`
* `Mul`

This will confirm that your binary base class works correctly.

### Step 3: Add unary operations

Implement:

* `Neg`
* `Sin`
* `Cos`

Ensure your unary base class properly handles variable discovery and assignment.

### Step 4: Add advanced operations

Implement:

* `Div`
* `Pow`
* `Log`

These require careful attention to mathematical behavior.

---

## 8. Using Your Expression Engine

Once implemented, you will be able to:

### List variables

```
expr.variables()
```

This helps to understand which variables must be supplied.

### Substitute expressions

```
expr.assign("x", Num(3))
```

This returns a *new* expression where all `x` values become `3`.

### Evaluate numerically

```
expr.evaluate({"x": 2, "y": 5})
```

You can compute the numeric result by supplying variable assignments.

### Print expressions

```
print(expr)
```

This shows a clear, human friendly structure of the mathematical expression.

---

## What to Submit

You should provide:

* All expression classes (`Num`, `Var`, unary classes, binary classes)
* The base classes (`Expression`, `UnaryOp`, `BinaryOp`)
* A small demo file that constructs several expressions and tests:

  * printing
  * variable extraction
  * evaluation
  * assignment

The demo should be short and verify that your classes behave correctly.

---

## 9. Automatic Differentiation

You now extend the engine so that every expression can be differentiated with respect to a variable.

### New method in `Expression`

Add this abstract method to the `Expression` base class:

```python
class Expression(ABC):
    # existing methods

    @abstractmethod
    def differentiate(self, var: str) -> "Expression":
        """Return the symbolic derivative with respect to the variable `var`."""
```

Each concrete expression class must implement this method using the usual calculus rules. Some hints:

* `Num` differentiates to `Num(0.0)`
* `Var(name)` differentiates to `Num(1.0)` if `name == var`, otherwise `Num(0.0)`
* Unary operators use the chain rule
* Binary operators use the standard product, quotient and power rules

The resulting expression tree does not have to be simplified yet. It only has to be mathematically correct.

### Constants like `e` and `pi`

You have two reasonable options:

1. Treat them as variables, for example `Var("e")` and `Var("pi")`. The user is then responsible for assigning numeric values when evaluating.
2. Add a separate `Const` class that stores both a name and a fixed numeric value.

For this assignment it is perfectly fine to treat `e` and `pi` as variables. If you prefer the `Const` design you may add it, but it is not required.

---

## 10. Simplification

Raw derivatives tend to be messy. To make them readable you will implement a simplification step.

### New method in `Expression`

Add another abstract method:

```python
class Expression(ABC):
    # existing methods

    @abstractmethod
    def simplify(self) -> "Expression":
        """Return a simplified version of this expression."""
```

Every concrete expression must implement `simplify`. The general idea is:

1. Recursively simplify subexpressions.
2. Apply algebraic rules to the simplified children.
3. If the entire expression has **no variables**, evaluate it to a single `Num`.

### Required simplification rules

You must support at least the following identities, where `X` represents any expression:

* `X * 1 = X`
* `1 * X = X`
* `X * 0 = 0`
* `0 * X = 0`
* `X + 0 = X`
* `0 + X = X`
* `X / X = 1`  (when you can safely detect that the numerator and denominator are structurally equal)
* `X / 1 = X`
* `X - 0 = X`
* `0 - X = -X`
* `X - X = 0`
* `log(X, X) = 1`
* Any expression that contains **no variables at all** should be collapsed to a single `Num` containing its numeric value.

These rules should be applied after recursively simplifying children, and you can apply several rules in sequence until the expression becomes stable.

You will need a notion of **structural equality** to check identities like `X / X` and `X - X`. One simple option is to compare the types and the fields of the subexpressions recursively.

---

## 11. Magical (special) methods in Python

Python has special methods whose names start and end with double underscores. They are sometimes called "magic methods". They let your objects interact naturally with Python operators and built in functions.

For example:

* `__str__` controls what `str(obj)` and `print(obj)` show
* `__add__` defines what `obj1 + obj2` means
* `__mul__` defines what `obj1 * obj2` means
* `__pow__` defines what `obj1 ** obj2` means
* `__neg__` defines what `-obj` means

You have already conceptually used `__str__` by returning readable string representations. You will now extend the engine with arithmetic magic methods so that expression objects can be combined using normal operators.

---

## 12. Using magical methods in the expression engine

Add operator methods in the `Expression` base class that create the appropriate expression objects. For example:

```python
class Expression(ABC):
    # existing abstract methods

    def __add__(self, other: "Expression") -> "Expression":
        return Add(self, ensure_expr(other))

    def __sub__(self, other: "Expression") -> "Expression":
        return Sub(self, ensure_expr(other))

    def __mul__(self, other: "Expression") -> "Expression":
        return Mul(self, ensure_expr(other))

    def __truediv__(self, other: "Expression") -> "Expression":
        return Div(self, ensure_expr(other))

    def __pow__(self, other: "Expression") -> "Expression":
        return Pow(self, ensure_expr(other))

    def __neg__(self) -> "Expression":
        return Neg(self)
```

Here `ensure_expr` is a small helper function that turns plain numbers into `Num` objects so that `Var("x") + 2` works naturally:

```python
def ensure_expr(value: Expression | float | int) -> Expression:
    if isinstance(value, Expression):
        return value
    return Num(float(value))
```

You may also implement the right hand versions such as `__radd__` and `__rmul__` so that expressions like `2 + Var("x")` also work. This is optional but recommended.

Once these methods exist, building expressions becomes much more natural:

```python
x = Var("x")
y = Var("y")
expr = 2 * x + Sin(4 * y) + Pow(Var("e"), x)
```

This uses normal Python operators but still constructs your symbolic expression tree.

---

## 13. Final deliverables

Your code should include at least the following components (names can be adapted to Python conventions as long as they are consistent):

* Base classes

  * `Expression` (with `evaluate`, `variables`, `assign`, `differentiate`, `simplify`, and the magic operator methods)
  * `UnaryOp` (or `UnaryExpression`)
  * `BinaryOp` (or `BinaryExpression`)

* Leaf and operation classes

  * `Num`
  * `Var`
  * `Sin`
  * `Cos`
  * `Neg`
  * Binary operators, for example `Add`, `Sub`, `Mul`, `Div`, `Pow`, `Log`

If you want to stay closer to the original Java wording you may name them `Plus`, `Minus`, `Mult` instead of `Add`, `Sub`, `Mul`, as long as the behavior matches.

* A small driver program, for example `expressions_demo.py`, that:

  1. Builds the expression `(2x) + sin(4y) + (e^x)` using your engine.
  2. Prints the expression.
  3. Prints the value of the expression with the assignment `x=2`, `y=0.25`, `e=2.71`.
  4. Computes and prints the derivative of the expression with respect to `x`.
  5. Evaluates that derivative under the same assignment and prints the result.
  6. Simplifies the derivative and prints the simplified expression.

Each of these items should be printed on its own line without extra labels or blank lines between them.

---

## 14. String representation rules

For consistency, your `__str__` methods should follow these formatting conventions:

* `Num` values may appear with a decimal point, for example `2.0`.
* Binary operators `+`, `-`, `*`, `/` use parentheses and spaces:

  * `(x + y)`
  * `(x - y)`
  * `(x * y)`
  * `(x / y)`
* Power uses parentheses and no spaces around `^`:

  * `(x^y)`
* Logarithm uses the form:

  * `log(x, y)` with a space after the comma
* Negation uses:

  * `(-x)`
* Trigonometric functions use standard notation:

  * `sin(x)`
  * `cos(x)`

Inner expressions may themselves be parenthesized, so nested parentheses are acceptable. The key requirement is to keep the format consistent so results are predictable and easy to read.

---
