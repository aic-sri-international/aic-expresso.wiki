Most multi-programmer projects have coding standards to keep them uniform. So we ask you to please follow the project coding conventions below, as well as fix violations when you see them:<br>

* A lot of the coding conventions here agree or are inspired by the book "[Clean Code](https://www.amazon.com/Clean-Code-Handbook-Software-Craftsmanship/dp/0132350882)", by Robert C. Martin, particularly Chapters 1-4, 10 and 14. We do not take all of his recommendations, but we do take the main spirit of the book, and his main recommendations.

* The most important guideline is very extensive and we refer to the book for a clear and concrete explanation. However, the main idea is to keep code elements (methods and classes) as simple as possible. They should only express the top level of their functionality and leave all further details to some other element. This typically means methods with only a few lines that delegate to other methods. This does result in longer programs, but programs that explicitly encode the high-level structure of the program, as opposed to expressing lower-level structures and leaving the work of identifying the high-level structure to people reading the code, which is time-consuming and error-prone. Besides, having the high-level structure explicitly represented greatly improves debugging. It's easy to debug a three-line method that delegates to a few methods in order to identify which of the invoked sub-methods is misbehaving, and then go debug that sub-method, as opposed to debugging a method that includes a lot of lower-level details that would be otherwise encapsulated in sub-methods.

* Note that much of the code does not follow the above guideline, which came later. When possible, do refactor code to adhere to it. That is also a great way to understand code in more depth, and to find bugs.

* A significant psychological barrier against the above guidelines is that code should not be committed just as soon as it is working. It must first be cleaned up to conform to the guidelines. This can be in itself a significant amount of work, so be prepared to put in that work.

* Use a variable to keep the returned value of a method (typically named `result`). This makes it easier to inspect this value while debugging:
```java
int result = function(a, b);
return result;
``` 
instead of
```java
return function(a, b);
``` 

* Use a single return statement per method. This makes it easy to add code that needs to be executed at the end of every execution of the method:
```java
int result;
if (condition) {
    result = 10;
else {
    result = 1;
}
System.out.println("Result is " + result);
return result;
``` 
instead of
```java
if (condition) {
    System.out.println("Result is 10");
    return 10;
else {
    System.out.println("Result is 1");
    return 1;
}
``` 

* Break long expressions by creating appropriate local variables:
```java
LiveSet<Factor> unionOfSiblingsExcludedFactors = unionOfAllButTheOneAt(subsIncludedFactors, subIndex);
LiveSet<Factor> excludedFactorsUnionSiblingsExcludedFactors = excludedFactors.union(unionOfSiblingsExcludedFactors);
LiveSet<Factor> result = excludedFactorsUnionSiblingsExcludedFactors.union(getFactorsAtRoot());
return result;
```
instead of
```java
LiveSet<Factor> result = excludedFactors.union(unionOfAllButTheOneAt(subsIncludedFactors, subIndex)).union(getFactorsAtRoot());
return result;
```

* The names of code elements should be very precise and descriptive of their properties and assumptions. We should be able to read a small method and understand what it does based on the names of the variables involved and the names of the sub-methods, without having to go look anywhere else. Assessing correctness of a code element should be a completely local affair.

* Identifiers should have non-abbreviated names, even if that makes them long. The reader should be able to tell what they mean without having to look it up somewhere.

* Most concepts should be interfaces; methods should have parameters of interface types, so they can be invoked even with future implementations of those interfaces. Usually there is a default implementation of an interface, which is prefixed by `Default` (for example, `DefaultCacheMap` for the interface `CacheMap`). If multiple implementations of an interface are likely to use the same code for some of their methods, an abstract implementation of the functionality is provided (for example, `AbstractRefiner` defines some common methods used by implementations of the `Refiner` interface).

* Fix and clean code that you realize is messy, confusing, or ambiguous. If something is not obviously correct, or its meaning is not clear, it is a great candidate for cleaning up. This is particularly useful while you work on understanding what a piece of code does, because reorganizing it helps understanding it and leads to better code at the same time. If the reorganization is too time-consuming and the code is not broken, mark it with a `// TODO` tag and explain the issue with enough details that an outsider can understand what needs to be done. 

* When introducing new functionality, reorganize the code as much as possible to re-use whatever old functionality overlaps with the new one, as opposed to duplicating functionality, or writing similar functionality. This takes more immediate time but improves the overall project by a lot. Ideally, there should be no duplication of code implementing the same concept or idea.

* Avoid using collection classes such as `Map<>` and `List<>` as to represent objects that have meaning besides that.
For example, graphs can be seen as a collection of edges, but instead of simply using `List<Edge>` to represent them,
it is better to define an interface `Graph` whose implementations contain a `List<Edge>` object.
This makes the concept more explicit,
and gives flexibility to change the representation later if need be.
Also, it makes it easier to find this type of object without getting other maps and lists in the mix.

So far, the guidelines have been more conceptual. The remaining ones are more concrete, and mostly about specific formatting.

* Do not hard-code class names in strings and comments, because they change and refactoring tools will usually fail to identify them. When referring to a class in a javadoc comment, always use the {@link ...} tag, and when adding a class name in a String, use:<br>

  ```java
  String message = "Object of class '" + SomeClass.class.getSimpleName() +
                 "' expected but was a " + object.getClass().getSimpleName() + " instead";
  ```

  instead of:<br>

  ```java
  String message = "Object of class 'SomeClass' expected but was a " + object.getClass().getSimpleName() + " instead";
  ```

  You may want to omit `getSimpleName()` if you need full class names.

* Code blocks (in `while` and `if` statements, for instance) should be surrounded by curly braces (`{}`), even if they are a single statement. This makes it easier to add and remove statements, since one does not need to be concerned with the braces. The initial curly brace should be at the end of the line preceding the block (e.g. `while (...) {`).

* `else` should be placed in a new line from the braces of the previous then block. The reason is that this form allows for quick commenting out of conditions and their blocks, for example:<br>

  ```java
  if (happy) {
    doHappyThings();
  }
  else if (kindOfHappy) {
    doSomewhatHappyThings();
  }
  else {
    cryALittle();
  }
  ```

  instead of:<br>

  ```java
  if (happy) {
    doHappyThings();
  } else if (kindOfHappy) {   // else in the same line as closing } !
    doSomewhatHappyThings();
  } else {                    // and here too !
    cryALittle();
  }
  ```

* Conjunctions (or, analogously, disjunctions) must have one conjunct per line to facilitate debugging
(the debugger moves over a line at a time, so we can tell which condition fails):
  ```java
		boolean result = 
				type != null 
				&& type.isDiscrete() 
				&& measureSetOfI.compareTo(sampleSizeN) <= 0;
		return result;
  ```

* For punctuation and operators (commas, quotes, operators, etc), use the standard spacing (as used in regular text):
```java
a + b \\ instead of a+b
f(a, b, c) \\ instead of f(a,b,c)
System.out.println("This is the value " + value + "."); \\ instead of System.out.println("This is the value "+value+".");
```

* Instead of boolean arguments, consider using enum types, because the meaning of a boolean argument is harder to understand, or at least add a comment indicating the meaning:

```java
function(true); // what is true?
function(SUNNY); // using an enum is clear
function(true /* sunny */); // also acceptable
```

* Long lines should be rare if you break long expressions by introducing local variables.
However, they still occur sometimes. Break them around column 100, but do it in a naturally separating point (such as an assignment operator) and not arbitrary:
```java
ArrayList<RedirectingLiveSet<Factor>> subsIncludedFactors =
				mapIntoArrayList(subsRoots, s -> makeInitialSubIncludedFactors(s));
\\ instead of
ArrayList<RedirectingLiveSet<Factor>> subsIncludedFactors = mapIntoArrayList(subsRoots, s -> 
                                                        makeInitialSubIncludedFactors(s));
```

* The code should produce no compiler warnings when committed to the repository. This way, when a programmer gets a warning, they know it is something that really needs to be attended to.

* We use unit testing, so the code should be passing all tests when committed to the repository.

* Use `LinkedHashMap` and `LinkedHashSet` rather than `HashMap` and `HashSet` whenever possible, as the former makes code more predictable and stable, but use interfaces Map and Set when defining return types, as well as types of variables and parameters.