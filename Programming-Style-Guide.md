# Programming Style Guide
## PEP 8
* ### **Maximum Line Length:**
Limit all lines to a maximum of 79 characters.
* ### **Indentation:**
Use 4 spaces per indentation level.
* ### **Blank Lines:**
Surround top-level function and class definitions with two blank lines.
* ### **Source File Encoding:**
Code in the core Python distribution should always use UTF-8.
* ### **Imports:**
Imports should usually be on separate lines.
* ### **Module level dunder names:**
Module level "dunders" (i.e. names with two leading and two trailing underscores) such as __all__, __author__, __version__, etc.
* ### **Block Comments:**
Block comments generally apply to some (or all) code that follows them, and are indented to the same level as that code. Each line of a block comment starts with a # and a single space (unless it is indented text inside the comment).
Paragraphs inside a block comment are separated by a line containing a single #.
* ### **Inline Comments:**
Use inline comments sparingly.
An inline comment is a comment on the same line as a statement. Inline comments should be separated by at least two spaces from the statement. They should start with a # and a single space.
* ### **Prescriptive: Naming Conventions:**
Never use the characters ‘l’ (lowercase letter el), ‘O’ (uppercase letter oh), or ‘I’ (uppercase letter eye) as single character variable names.
In some fonts, these characters are indistinguishable from the numerals one and zero. When tempted to use ‘l’, use ‘L’ instead.
* ### **Class Names:**
Class names should normally use the CapWords convention.
* ### **Type variable names:**
Names of type variables introduced in PEP 484 should normally use CapWords preferring short names: T, AnyStr, Num. It is recommended to add suffixes _co or _contra to the variables used to declare covariant or contravariant.
* ### **Function Names:**
Function names should be lowercase, with words separated by underscores as necessary to improve readability.
* ### **Function and method arguments:**
1. Always use self for the first argument to instance methods.
2. Always use cls for the first argument to class methods.
* ### **Recommendations:**
1. Also, beware of writing if x when you really mean if x is not None – e.g. when testing whether a variable or argument that defaults to None was set to some other value. The other value might have a type (such as a container) that could be false in a boolean context!
2. Use is not operator rather than not ... is. While both expressions are functionally identical, the former is more readable and preferred.
3. Comparisons to singletons like None should always be done with is or is not, never the equality operators.
4. For example, do not rely on CPython’s efficient implementation of in-place string concatenation for statements in the form a += b or a = a + b. This optimization is fragile even in CPython (it only works for some types) and isn’t present at all in implementations that don’t use refcounting. In performance sensitive parts of the library, the ''.join() form should be used instead. 
5. Be consistent in return statements. Either all return statements in a function should return an expression, or none of them should. If any return statement returns an expression, any return statements where no value is returned should explicitly state this as return None, and an explicit return statement should be present at the end of the function (if reachable).


## Links
* **[Back to Principal Page](https://github.com/Juanz231/TechnoStyleFashion/wiki)**
* **[PEP 8 Org](https://pep8.org/#programming-recommendations)**
