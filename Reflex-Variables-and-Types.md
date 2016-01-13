# Variables and Types

Variables in Reflex are created upon first declaration and can be named using the letters of the alphabet and the digits 0 - 9. Some examples of variable names are shown below:

| Variable Name | Valid
| --- | --- |
| abc | Yes |
| aB0 | Yes |
| a*3 | No (contains a *) |
| reflex | Yes |
| _var | No (contains a \_) |
| println | No (Reserved word) |

Types in Reflex are inferred from the context in which a value is assigned, and wherever possible a type will be coerced into another if the other type is needed for a context. The types are listed below:

| Type | Example | Description |
| --- | --- | --- | 
| string | `'Hello'` | A string, an array of characters |
| number | `4.0` | A number, either an integer or a float, depending on context |
| boolean | `true` | A boolean value, either true or false |
| list | `[ 1, 2, 3]` | A list of values |
| map | `{ 'key' : 'value' }` | An associate map, mapping keys (strings) to values. |
| date | `date()` | A date |
| time | `time()` | A time |
| file | `file('test.txt')` | A file object, used to read or write data. |
| nul | `null` | An object representing a nul value.|
| void | `void`| An object representing "no" object.|
| lib | `lib(className)` | An object representing a Reflex library. |

# Initialization

Reflex types are determined by context - for example the result of calling the built-in `size` function is a number, so assigning a variable to the result of calling that function will result in a numeric variable being created. Another way of defining the type of a variable is to initialize it. Reflex uses the format of the initialization to determine the type.

A variable initialization can also be prefixed with the keyword `const`. This keyword ensures that the value of this variable will be unchanged after first assignment, and that the variable will be accessible globally, including within functions.

## String

The string type is initialized through a statement enclosed in either single quotes or double quotes. The double quote version allows you to perform simply substitution of variables within the string, as is seen in the examples below:

    // String initialization
    a = 'world';
    b = 'hello';
    c = 'hello, world';
    d = "${a}, ${b}"; // equivalent to the value of c
    const e = "There's a string in here somewhere";
