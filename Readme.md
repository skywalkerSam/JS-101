# [introduction To JavaScript](https://www.freecodecamp.org/learn/javascript-v9/)

w/ freeCodeCamp.org

- **immutability** means that once something is _created_, it **cannot be changed**.

- A `function()` is a reusable block of code that performs a specific task and can be called with various inputs.

- A `method` is a _type of function_ that is associated with an `object`, meaning it operates on the data contained _within that object_.

- An `argument` is a `value` you give to a `function` or `method` when you call it, **enabling that function or method** to perform its task using the **specific information you provide**.

- A **compiler** translates high-level programming language code into **machine-readable** code, which creates an **executable** file.

&nbsp;

## JavaScript is a Dynamically Typed Language

it means that **you don't have to specify the data type of a variable** when you declare it. The JavaScript engine **automatically determines** the data type based on the value assigned to the variable **during execution**.

```js
let error = 404; // JavaScript treats error as a number
error = "Not Found"; // JavaScript now treats error as a string
```

`Note`: The **flexibility** of **dynamic typing** makes JavaScript more **forgiving** and easy to work with for **quick scripting**, but it can also introduce **"bugs"** that may be **harder to catch**, especially as your program grows larger\*

### Statically Typed Languages

in **statically typed** languages like `C#` or `C++`, **you must declare the data type of a variable when you create it**, and that type **cannot** be _changed_.

- Other languages, like `C#`, that are **not dynamically typed** would result in an error:

  ```c
  int error = 404; // value must always be an integer
  error = "Not Found"; // This would cause an error in C#
  ```

`Note`: Statically typed languages enforce **stricter rules** that can **prevent certain errors before the program runs**, but they **require more upfront declaration** and offer **less flexibility** in changing _types_.

### Dynamic vs. Static

- The difference between dynamic typing and static typing lies in the **flexibility vs. the safety of your code**.

- Dynamically typed languages offer **flexibility** but at the cost of **potential runtime errors\***.

- Statically typed languages **enforce a fixed variable type**.

&nbsp;

## `undefined` vs `null`

- `undefined` means a variable has been declared but hasn't been given a value yet.

  ```javascript
  let thingsBe;
  console.log(thingsBe); // undefined
  ```

- `null` means the variable has been intentionally set to "nothing" and does not hold any value.

  ```javascript
  let go = null;
  console.log(go); // null
  ```

&nbsp;

## Naming A Variable

Good naming practices makes your code **self-documenting** reducing the need for _extensive comments_ and making it easier for other developers including your _future self_ to understand your code.

Variable naming conventions:

- Variable names should be **descriptive** and **meaningful**.
  - it is best to keep variable names **readable** by using _letters_, _numbers_, _underscores_, or _dollar signs_ (`$`).

  - They can **NOT** start with a `number`. They must begin with a `letter`, an underscore (`_`), or a dollar sign (`$`).

    ```javascript
    // invalid variable name
    let 1stPlace;   // starts with a number

    let age;
    let _score;
    let $total;
    ```

- Variable names should **NOT** contain **spaces**(` `) or **special characters**, _except_ for underscore (`_`) and dollar sign (`$`).
  - Do **NOT** use _special characters_ like, exclamation points (`!`), or at (`@`) symbols in your variable names.

- Variable names should be **camelCase** like, `cityName`, `isLoggedIn`, and `veryBigNumber`.
  - in JavaScript, variable names are `case-sensitive`, meaning the word `age` in all _lowercase_ and the word `Age` with a capital `A` are considered **different** _variables_.

    ```javascript
    let age = 25;
    let Age = 30;
    console.log(age); // 25
    console.log(Age); // 30
    ```

  - This is why it's _important_ to stick with a _consistent naming convention_ like **camelCase**.
    - **camelCase** is where the **first word** is all **lowercase** and each **subsequent** word starts with **an uppercase** letter.

      ```javascript
      let thisIsCamelCase;
      let anotherExampleVariable;
      let freeCodeCampStudents;
      ```

- Variable names should **NOT** be **reserved keywords**.
  - There are certain _keywords_ in JavaScript that you can **NOT** use as _variable_ names, such as `let`, `const`, `function`, or `return`, as they are _reserved_ for the _language itself_.

&nbsp;

For **boolean** variables, it's a common practice to use _prefixes_ such as `is`, `has`, or `can`.

```js
let isLoading = true;
let hasPermission = false;
let canEdit = true;
```

- This immediately tells the reader that the variable is a _boolean_.

&nbsp;

## `let`

- The `let` keyword allows you to declare variables that can be updated or reassigned later.

  ```javascript
  let score = 10;
  console.log(score); // 10
  score = 20;
  console.log(score); // 20
  ```

&nbsp;

## `const`

- const is used to declare variables that are **constant**.

- Once you assign a value to a variable declared with const, you **cannot reassign** it.

This makes const _ideal_ for values that **you don't want to change accidentally**, or otherwise, during the execution of the program.

```javascript
const MAX_SIZE = 100;
console.log(MAX_SIZE); // 100

// Once MAX_SIZE is assigned the value 100, it cannot be changed.

MAX_SIZE = 200; // This will result in an error
```

- Variables declared with `const` must be assigned a value at the time of declaration.

  ```javascript
  const PI; // Error: Missing initializer in const declaration
  ```

- Use const when you want to declare variables that should **remain constant**, like **configuration values** or **settings** that shouldn't be changed \*accidentally\*\*

`Note`: You can also use the `var` keyword, but it's **not as recommended anymore**. The `var` is kind of like `let`, except it has a **wider scope**, which is more likely to **cause problems\*** in your _program_.

&nbsp;

## `var`: NOT Recommended!

The `var` keyword in JavaScript is one of the _original_ ways to declare variables.

However, over time certain drawbacks of using `var` became apparent leading to the introduction of `let` and `const` in 2015.

- A problem with `var` is that it **allows you to redeclare the same variable multiple times** without throwing an _error_.
  - This can lead to **accidental overwrites** and make _debugging_ more difficult.

  ```js
  var num = 5;
  console.log(num); // 5

  // This is allowed and doesn't throw an error
  var num = 10;
  console.log(num); // 10
  ```

- The most significant issue with `var` is the **lack of block scoping**.
  - Variables declared with `var` inside a _block_ like an `if` statement or a `for` loop are still **accessible outside the block**.

  ```js
  if (true) {
    var num = 5;
  }
  console.log(num); // 5
  ```

  - This behavior can lead to unintended **variable leaks** and make your code more prone to _bugs_.

`Note`: While `var` is still part of JavaScript and works in all browsers, it's generally recommended to use `let` and `const` in modern JavaScript development. They provide **clear scoping rules**, help **prevent common pitfalls**, and make your code's behavior more _predictable_.

&nbsp;

## "Strings"

A string is a **sequence of characters** wrapped in either **single quotes** (`''`), **double quotes** (`""`) or **backticks** (``).

- Strings are **primitive** data types, and they are **immutable**.

  ```js
  let correctWay = "This is a string";
  let alsoCorrect = "This is also a string";
  ```

- **immutability** means that once a string is **created**, you **cannot change the characters** in the string. However, you can still **reassign strings** to a _new value_.

  ```js
  let firstName = "Sam";
  firstName = "Sammy"; // Reassigning the string to a new value
  ```

&nbsp;

## String Concatenation

### w/ `+`

- One disadvantage of using the `+` operator for string concatenation is that it can lead to **spacing issues** if you don't carefully manage the spacing between the concatenated strings.

- `+` operator is best for _simple concatenation_, especially when you need to combine a few strings or variables.

  ```javascript
  let firstName = "John";
  let lastName = "Doe";

  let fullName = firstName + lastName;
  console.log(fullName); // "JohnDoe"
  ```

### w/ `+=`

- if you need to **add or append** to an existing string, then you can use the `+=` operator.

- `+=` operator is useful when building up a string step by step or _appending_ new content to an existing string variable.

  ```javascript
  let greeting = "Hello";
  greeting += ", John!";

  console.log(greeting); // "Hello, John!"
  ```

### w/ `concat()`

- `.concat()` method is beneficial when you need to _concatenate multiple strings_ together.

  ```javascript
  let firstName = "John";
  let lastName = "Doe";
  let fullName = firstName.concat(" ", lastName);
  console.log(fullName); // John Doe
  ```

  &nbsp;

## Working w/ Strings

in JavaScript, strings are treated as sequences of characters, and _each character_ in a string can be accessed using bracket notation (`[]`).

- This allows you to **retrieve a specific character** from a string based on its _position_, which is called its `index`.
  - An **index** is the **position of a character within a string**, and it is `zero-based`.
    - This means that the **first character** of a string has an index of `0`, the **second** character has an index of `1`, and so on...
      - For example, in the string `hello`, the character `h` is at index `0`, `e` is at index `1`, `l` is at index `2`, and so on...

        ```js
        let greeting = "hello";
        console.log(greeting[1]); // "e"
        ```

- The `length` property of a string tells you **how many characters it contains**, so to access the last character, you would subtract one from the length.
  - in this case, the `length` of `hello` is `5`, and the last character (`o`) is at index `4` which is `5 - 1`.

    ```js
    let greeting = "hello";
    console.log(greeting[greeting.length - 1]); // "o"
    ```

### `toString()`

This is a fundamental feature in JavaScript that **converts a value to its string representation**.

- it can be used for **numbers**, **booleans**, **arrays**, and **objects**.

  ```js
  const num = 10;
  console.log(num.toString()); // "10"
  ```

  ```js
  const arr = [1, 2, 3];
  console.log(arr.toString()); // "1,2,3"
  ```

  - Arrays have a **custom implementation of `toString()`** that converts each element to a string and joins them with commas.

  ```js
  const person = {
    name: "John",
    age: 30,
    isStudent: true,
  };

  console.log(person.toString()); // "[object Object]"
  ```

  - When `toString()` method is used with objects, the **result will not be a stringified version of the object properties**. The result will be the _default string representation_ for the object which is `[object Object]`.
    - To get a stringified version of the `person` object properties you'll need to use `JSON.stringify()`.

&nbsp;

This method accepts **an optional radix** which is a number from `2` to `36`.

- This radix represents the **base**, such as `base 2` for _binary_ or `base 8` for _octal_.
  - if the radix is not specified it **defaults to `base 10`**, which is _decimal_.

  ```js
  const num = 10;
  console.log(num.toString(2)); // "1010"
  ```

  - Useful for converting **numbers to binary**.)

&nbsp;

## Escape Sequence Characters

### `\n` (Newline Character)

- in many programming languages, including JavaScript, you can create **a newline in a string** using a special character called an `escape sequence`. The most common escape sequence for _newlines_ is `\n`.

  ```js
  /**
   "Roses are red,
  Violets are blue,
  JavaScript is fun,
  And so are you." 
   **/
  let poem =
    "Roses are red,\nViolets are blue,\nJavaScript is fun,\nAnd so are you.";
  console.log(poem);
  ```

  &nbsp;

### Escaping String: `\"` (inner Quote)

```js
let statement = "She said, "Hello!""; //This will throw an error.(

let statement = "She said, \"Hello!\"";
console.log(statement); // She said, "Hello!"
```

&nbsp;

### Escaping String: `\'` (Single Quote)

```js
let quote = "It's a beautiful day!";
console.log(quote); // It's a beautiful day!
```

`Note`: The backslash (`\`) tells JavaScript to treat the _quotes_ as **literal characters**, so they appear correctly in the output.

&nbsp;

## Template Literals (``) & String interpolation (`${}`)

Template Strings are defined with backticks (``). They allow for **easier string manipulation**, including **embedding variables and expressions** directly inside a _string_, a feature known as **_string interpolation_**.

```js
const name = "Alice";
const age = 25;
const message = `My name is ${name} and I am ${age} years old.`;

console.log(message);
```

- Supports **multi-line** strings.
  - With **regular strings**, you would need to use escape characters (`\n`) to create new lines. With **template literals**, you can simply write the string across multiple lines, and the **formatting is preserved**:

  ```js
  let poem = `Roses are red,
  Violets are blue,
  JavaScript is fun,
  And so are you.`;

  console.log(poem);
  ```

- A **powerful** and **flexible** way to work with strings.
  - Embed **JavaScript expressions directly within the string**, like in this example:

  ```js
  const song = "Bohemian Rhapsody";
  const score = 9.5;
  const highestScore = 10;
  const output = `One of my favorite songs is "${song}". I rated it ${
    (score / highestScore) * 100
  }%.`;

  console.log(output);
  ```

&nbsp;

## `indexOf()`

To **locate** the position of a **substring** inside of a _string_. it returns the **initial position** of the string starting with the index of `0`.

```js
let sentence = "JavaScript is awesome!";
let position = sentence.indexOf("awesome!");

console.log(position); // 14
```

- if the substring is **not found**, `indexOf()` returns `-1`.

  ```js
  let sentence = "JavaScript is awesome!";
  let position = sentence.indexOf("fantastic");

  console.log(position); // -1
  ```

- You can also specify **where to begin** searching within the string by providing a **second argument** to `indexOf()`.

  ```js
  let sentence = "JavaScript is awesome, and JavaScript is powerful!";
  let position = sentence.indexOf("JavaScript", 10);

  console.log(position); // 27
  ```

- The `indexOf()` method is **case sensitive**.

  ```js
  console.log("freeCodeCamp".indexOf("F")); // -1
  ```

&nbsp;

## `includes()` method

The `includes()` method is used to check **if a string contains a specific substring**. If the substring is found within the string, the method returns `true` otherwise, it returns `false`.

- **Case-sensitive**

```js
let phrase = "JavaScript is awesome!";
let result = phrase.includes("awesome");

console.log(result); // true

let phrase = "JavaScript is awesome!";
let result = phrase.includes("Awesome");

console.log(result); // false
```

- You can also use the `includes()` method to check for a substring starting at a specific `index` in the string by providing a second parameter:

  ```js
  let text = "Hello, JavaScript world!";
  let result = text.includes("JavaScript", 7);

  console.log(result); // true
  ```

&nbsp;

## `slice()` method

The `slice()` method allows you to **extract a portion of a string** and **returns a new string**, without modifying the original string.

- it takes two parameters: the **starting** index and the _optional_ **ending** index.

  ```js
  string.slice(startIndex, endIndex);
  ```

```js
let message = "Hello, world!";
let greeting = message.slice(0, 5);

console.log(greeting); // Hello
```

- if you **omit the second parameter**, `slice()` will extract everything **from the start index to the end** of the string:

  ```js
  let message = "Hello, world!";
  let world = message.slice(7);

  console.log(world); // world!
  ```

- You can also use **negative numbers as indexes**. When you use a negative number, it **counts backward from the end** of the string:

  ```js
  let message = "JavaScript is fun!";
  let lastWord = message.slice(-4);

  console.log(lastWord); // fun!
  ```

&nbsp;

## `toUpperCase()`

The `toUpperCase()` method **converts all the characters to uppercase** letters and **returns a new string** with all uppercase characters.

```js
let greeting = "Hello, World!";
let uppercaseGreeting = greeting.toUpperCase();

console.log(uppercaseGreeting); // "HELLO, WORLD!"
```

&nbsp;

## `toLowerCase()`

The `toLowerCase()` method **converts all characters in a string to lowercase**.

- Standardize input, such as when comparing **user-provided** text or making **case-insensitive** checks.

```js
let shout = "I AM LEARNING JAVASCRIPT!";
let lowercaseShout = shout.toLowerCase();

console.log(lowercaseShout); // "i am learning javascript!"
```

&nbsp;

## Trim Whitespace from a String

When working with strings in JavaScript, it's common to encounter **unwanted whitespace** at the beginning or end of a string. Whitespace can **interfere with operations** like **comparison**, **storage**, or **display**,

- Whitespace refers to **spaces**, **tabs**, or **line breaks** that occur in a string but are **not visible characters**.

&nbsp;

### `trim()`

The `trim()` method is the most commonly used way to **remove whitespace** from both **the beginning** and **the end** of a string.

- Removes all the leading and trailing spaces.

```js
let message = "   Hello!   ";
console.log(message); // "   Hello!   "

let trimmedMessage = message.trim();
console.log(trimmedMessage); // "Hello!"
```

`Note`: Any whitespace **within the string** (_between words_) is left **untouched** by `trim()`.

&nbsp;

### `trimStart()`

`trimStart()` removes whitespace from the **beginning** (_start_) of the string.

```js
let greeting = "   Hello!   ";
console.log(greeting); // "   Hello!   "

let trimmedStart = greeting.trimStart();
console.log(trimmedStart); // "Hello!   "
```

&nbsp;

### `trimEnd()`

`trimEnd()` removes whitespace from the **end of the string**.

```js
let greeting = "   Hello!   ";
console.log(greeting); // "   Hello!   "

let trimmedEnd = greeting.trimEnd();
console.log(trimmedEnd); // "   Hello!"
```

&nbsp;

## `replace()` method

The `replace()` method in JavaScript allows you to **find** a specified value (like a **word** or **character**) in a string and **replace** it with another value. The method **returns** a _new string_ with the replacement and leaves the original unchanged.

```js
string.replace(searchValue, newValue);
```

- Case-sensitive

- `searchValue` is the value you want to _search_ for in the string. It can be either a **string** or a regular expression (**regex**), which describes patterns in text.

- The `newValue` is the value that will **replace** the `searchValue`.

  ```js
  let text = "I love JavaScript!";
  console.log(text); // "I love JavaScript!"

  let newText = text.replace("JavaScript", "Elixir");
  console.log(newText); // "I love Elixir!"
  ```

`Note`: By default, the `replace()` method will only **replace the first occurrence** of the `searchValue`.

&nbsp;

### `replaceAll()` method

it replaces all of the occourences of the `searchValue`.

&nbsp;

## `repeat()` method

The `repeat()` method is a built-in function in JavaScript that allows you to **repeat a string a specified number of times**. it is used for **string duplication**.

```js
string.repeat(count);
```

- `string` is the string that you want to **repeat**, and `count` is the _number of times_ you want the string to be repeated.

  ```js
  let word = "Hello!";
  let repeatedWord = word.repeat(3);
  console.log(repeatedWord); // "Hello!Hello!Hello!"
  ```

- The `count` parameter must be a **non-negative** number. if you pass a negative number, JavaScript will throw a `RangeError`.

  ```js
  let word = "Test";
  console.log(word.repeat(-1)); // Throws RangeError: Invalid count value
  ```

- The `count` must be a **finite** number. if you try to repeat a string an **_infinite_** number of times or use `Infinity` as the count, you will also get a `RangeError`.

  ```js
  let word = "Test";
  console.log(word.repeat(Infinity)); // Throws RangeError: Invalid count value
  ```

  - in JavaScript, `Infinity` is a special value that represents an **infinite quantity**. it is used to denote numbers that are _larger than any finite number_.

- if the count is **not an integer** (such as a _decimal_ like `2.5`), the `repeat()` method will **round** it down to the nearest integer.

  ```js
  let word = "Test";
  console.log(word.repeat(2.5)); // "TestTest"
  ```

- if you pass `0` as the `count`, the `repeat()` method will return an empty string (`""`).

&nbsp;

## `prompt()` method

One of the simplest ways to **get input from a user** through a small **pop-up dialog** box.

```js
prompt(message, default);
```

- Basic Example

  ```js
  const btn = document.getElementById("prompt-btn");
  const output = document.getElementById("output");

  btn.addEventListener("click", () => {
    const userName = prompt("What is your name?", "User");
    output.textContent = "Hello, " + userName + "!";
  });
  ```

  - Returns the input as a **string**.

  - `null` signifies that the user **did not** provide any **input**.

  - `prompt()` method will **halt the execution** of the script **until the user interacts** with the _dialog box_.

&nbsp;

`Note`: While `prompt()` is useful for **quick testing** or **small applications**, it's generally **avoided** in modern, complex web applications due to its **disruptive nature** and **inconsistent behavior** across different _browsers_.

&nbsp;

## American Standard Code for Information Interchange (`ASCII`)

ASCII is **a system for encoding characters** such as letters, digits, and symbols into **numerical** values.

- Each **character** is mapped to a **specific** number.

- For example, `A` is represented by the number `65`, while `a` is represented by `97`.

- JavaScript strings use Unicode (`UTF-16`) internally, ASCII values match the first `128` Unicode characters.
  - Uppercase and lowercase English letters (`A-Z`, `a-z`).
  - Numbers (`0-9`).
  - Common punctuation marks and symbols (`!`, `@`, `#`, and _so on_).
  - Control characters (such as **newline** and **tab**).

in JavaScript, you can access the **numeric code of a character** using the `charCodeAt()` method. This method **returns the UTF-16 code** unit of the character at a specified **index**. For the first `128` _characters_, this value matches the ASCII code.

```js
let letter = "A";
console.log(letter.charCodeAt(0)); // 65
```

The `fromCharCode()` method allows you to do the **opposite**: convert a **UTF-16** code unit (which matches ASCII for basic characters) into its **corresponding character**.

```js
let char = String.fromCharCode(65);
console.log(char); //  A

let char = String.fromCharCode(97);
console.log(char); // a
```

`Note`: These methods are particularly useful when you need to **manipulate or compare characters based on their numeric code values**.

&nbsp;

## A Semicolon (`;`)

Semicolons are primarily used to **mark the end of a statement**. This helps the JavaScript engine understand **the separation of individual instructions**, which is crucial for correct execution and termination.

- Semicolons help **delineate statements**, and improve _code readability_ and \*reliability\*\*.

  ```js
  let message = "Hello, World!"; // first statement ends here
  let number = 42; // second statement starts here
  ```

Just as a period (`.`) marks the **end of a sentence** in _English_, a semicolon (`;`) signifies the **end of an executable line of code** in _JavaScript_.

- This allows the JavaScript engine to distinguish between separate commands.

Without the semicolon, the JavaScript engine \*might\*\* have trouble interpreting where one statement ends and another begins.

- Semicolons help **prevent ambiguities** in code execution and ensure that statements are _correctly terminated_.

&nbsp;

`Note`: While JavaScript has Automatic Semicolon Insertion (**ASI**) that can add semicolons automatically, explicitly including them improves code clarity and helps prevent errors that may arise from _unexpected_ ASI behavior.

&nbsp;

## Comments in JavaScript

Any line of code that is _commented_ out is **ignored** by the JavaScript engine. Comments are used to **explain code**, **make notes**, **documentation**, or **temporarily disable code**.

- They are there solely for the benefit of people **reading the code**, whether that's you or someone else.

- The comment provides important context for why "this" code _exists_.

### Single line (`//`)

```js
// I am a single line comment in JavaScript
```

### Multi-line (`/* */`)

```js
/*
 I am a multiline comment.
 This is helpful for longer explanations.
*/
```

While comments are **useful** in programming, it is important to **avoid over-commenting**. You don't need to comment on every single line of code, especially if the code is straightforward and self-explanatory.

&nbsp;

`Note`: The goal is to **enhance readability**, **do not clutter** the code with _unnecessary_ explanations.

&nbsp;

## Data Types

- `Number`: A number represents both **integers** and **floating-point** values.
  - **Floating point**: A floating point number is a number with a **decimal** point.
    - in JavaScript, there is **NOT** a _dedicated_ Float data type. instead, all numbers, including both **integers** and **floating-point** numbers, are _represented_ by a single `Number` type.

- `String`: A string is a **sequence of characters**, or **text**, enclosed in **quotes**.
  - `"I like coding"` and `'JavaScript is fun'` are examples of strings.

- `Boolean`: A boolean represents one of two possible values: `true` or `false`.
  - To represent a condition, such as `isLoggedIn = true`.

- `Undefined`: An undefined value is a variable that has been declared but **not assigned** a value.

- `Null`: A value is an `empty` value, or a variable that has `intentionally` been assigned a value of null.

- `Object`: An object is a collection of **key-value** pairs. The key is the property _name_, and the value is the property _value_.
  - Here, the `pet` object has three properties or **keys**: `name`, `age`, and `type`. The values are `Fluffy`, `3`, and `dog`, respectively.

    ```js
    let pet = {
      name: "Fluffy",
      age: 3,
      type: "dog",
    };
    ```

- `Symbol`: The Symbol data type is a **unique** and **immutable** value that may be used as an **identifier** for object properties.
  - in this example below, two symbols are created with the **same description**, but they are **not equal**.

    ```js
    const crypticKey1 = Symbol("saltNpepper");
    const crypticKey2 = Symbol("saltNpepper");
    console.log(crypticKey1 === crypticKey2); // false
    ```

- `BigInt`: When the number is **too large** for the `Number` data type, you can use the `BigInt` data type to represent **integers of arbitrary length**.
  - By adding an `n` to the end of the number, you can create a BigInt.

    ```js
    const veryBigNumber = 1234567890123456789012345678901234567890n;
    ```

&nbsp;

## Primitive & Non-Primitive Data Types

The two categories of data types behave differently in terms of **how they are stored in memory** and **how they are being manipulated by programs**.

&nbsp;

### **Primitive** Data Types

Primitive data types are **the simplest form of data** in JavaScript. These types are called "primitive" because they **represent single values** and **are not objects**.

- number

- bigint

- string

- boolean

- null

- undefined

- symbol

When you work with primitive data types, you're **dealing directly with their values**. For example, when you create a variable with a primitive value, that value is stored directly in the variable.

Primitive values are **immutable**, which means once they are created, their value cannot be changed. However, you can **reassign a new value** to the variable.

```js
let num1 = 5;
let num2 = num1;
num1 = 10;

console.log(num2); // 5
```

&nbsp;

### **Non-Primitive** Data Types

Non-primitive types are **complex** and **can hold multiple values** as _properties_ or _elements_.

- objects

- arrays

- functions

When you create a variable with a non-primitive value, **what's stored in the variable is actually a reference to the location in memory where the object is stored**, not the object itself. This leads to some important differences in behavior.

```js
const originalPerson = { name: "John", age: 30 };
const copiedPerson = originalPerson;

originalPerson.age = 31;

console.log(copiedPerson.age); // 31
```

- This occurs because both `originalPerson` and `copiedPerson` are **referencing the same object in memory**.

&nbsp;

## Shallow Copies

in JavaScript, **when you assign an object to another variable**, **you're copying the reference to the object**, NOT the object itself. This is known as **shallow copying** by reference.

As a result, any **changes** made to the object through **one reference** are **reflected in all references** to that object.

```js
const originalArray = [{ id: 1 }, { id: 2 }, { id: 3 }];
const filteredArray = originalArray.filter((item) => item.id > 1);
filteredArray[0].id = 4;

console.log(originalArray); // [{ id: 1 }, { id: 4 }, { id: 3 }]
```

&nbsp;

## Deep Copy

To avoid the consequences of shallow copying, use deep copies.

One way to do that is by **stringifying** the object to json and **parsing it back to a javascript object**.

```js
const originalArray = [{ id: 1 }, { id: 2 }, { id: 3 }];

const newArray = JSON.parse(JSON.stringify(originalArray));
// const newArray = originalArray;

const filteredArray = newArray.filter((item) => item.id > 1);
filteredArray[0].id = 4;

console.log(originalArray); // [{ id: 1 }, Object { id: 2 }, Object { id: 3 }]
```

&nbsp;

## `null` vs. `undefined`

in JavaScript, `null` and `undefined` are two distinct data types that **represent the absence of a value**, but they **behave differently** in comparisons.

- A variable is `undefined` when it has been **declared but hasn't been assigned a value**. it is the **default value** of **uninitialized variables** and **function parameters** that weren't provided an _argument_.

- The `null` type is an assignment value that **represents a deliberate non-value**. it is often used to indicate that a variable **intentionally has no value**.

&nbsp;

## `typeof` Operator

The typeof operator is used to **check the data type of a variable**. it returns a _string_ indicating the _type_ of the variable.

```js
let age = 25;
console.log(typeof age); // "number"

let isLoggedIn = true;
console.log(typeof isLoggedIn); // "boolean"
```

- However, there's a well-known "_quirk_"/_bug_ in JavaScript when it comes to `null`. The `typeof` operator returns `"object"` for `null` values.

  ```js
  let user = null;
  console.log(typeof user); // "object"
  ```

  When the language was first implemented, values like `null` were represented as a **"special" type of object**, leading to this _unexpected_ result.

  _Unfortunately_, this has become **a part of the language**, and while it's confusing, it's something **you'll need to be aware of**.(

&nbsp;

## Number

The `Number` data type represents a **numeric** value. JavaScript uses one unified `Number` type to account for numbers.

```js
const wholeNumber = 50;
const decimalNumber = 4.5;
const negativeNumber = -7;

console.log(typeof wholeNumber); // number
console.log(typeof decimalNumber); // number
console.log(typeof negativeNumber); // number
```

- JavaScript's `Number` type includes various kinds of numeric values, ranging from simple **integers** and **floating-point** numbers to special cases like `Infinity` and `NaN`.
  - JavaScript can represent numbers that are beyond the maximum limit with `Infinity`. it comes up when **dividing a number by zero** or **exceeding the upper boundary** of the `Number` type.

    ```js
    const infiniteNumber = 1 / 0;
    console.log(infiniteNumber); // Infinity
    console.log(typeof infiniteNumber); // number
    ```

  - in JavaScript, some mathematical operations **don't result in a valid number**, i.e., why `NaN`, which stands for "Not a Number".

    ```js
    const notANumber = "hello world" / 2;
    console.log(notANumber); // NaN
    console.log(typeof notANumber); // number
    ```

&nbsp;

`Note`: Apart from the **standard decimal system** (`base 10`), JavaScript also **supports** numbers in different bases such as _binary_, _octal_, and _hexadecimal_. **Binary** is a `base-2` system that uses only digits `1` and `0`. **Octal** is a `base-8` system that uses only digits `0 to 7`. **Hexadecimal** is a `base-16` system that uses digits `0 to 9` and letters `a to f`, like you see in CSS _hex_ colors.

&nbsp;

## Arithmetic Operators

JavaScript provides tools to perform basic _arithmetic operations_ on numbers, such as **addition** (`+`), **subtraction** (`-`), **multiplication** (`*`), and **division** (`/`).

- JavaScript also includes operators for more _complex_ arithmetic operations, such as **remainder** (`%`) and **exponentiation** (`**`).

&nbsp;

`Note`: When you mix different operators in a single expression, the JavaScript engine follows a system called operator precedence to determine the order of operations. **Operator precedence determines the order in which operations are executed** in expressions.

&nbsp;

## Calculation with `Numbers` and `Strings`

JavaScript is a language where things sometimes work in surprising, or even **weird**, ways. One such surprise occurs when you **mix numbers and strings** in calculations.

- **Type coercion** is when a value from one data type is converted into another.

&nbsp;

### Number + String = String concatenation

in JavaScript, the `+` operator does **double duty**. It handles both **addition** and **string concatenation**.

```js
const result = 5 + "10";

console.log(result); // 510
console.log(typeof result); // string
```

- When you try to perform other arithmetic operations like **subtraction**, **multiplication**, or **division** with **a string and number**. In these cases, JavaScript tries to convert the string into a **number** before doing the math – another type coercion!

  ```js
  const subtractionResult = "10" - 5;
  console.log(subtractionResult); // 5
  console.log(typeof subtractionResult); // number

  const multiplicationResult = "10" * 2;
  console.log(multiplicationResult); // 20
  console.log(typeof multiplicationResult); // number

  const divisionResult = "20" / 2;
  console.log(divisionResult); // 10
  console.log(typeof divisionResult); // number
  ```

- But what if the **string isn't a number**? (`NaN`)

  ```js
  const subtractionResult = "abc" - 5;
  console.log(subtractionResult); // NaN
  console.log(typeof subtractionResult); // number

  const multiplicationResult = "abc" * 2;
  console.log(multiplicationResult); // NaN
  console.log(typeof multiplicationResult); // number

  const divisionResult = "abc" / 2;
  console.log(divisionResult); // NaN
  console.log(typeof divisionResult); // number
  ```

  - in the examples above, the string `'abc'` does not represent a valid numeric value, so JavaScript cannot convert it into a **meaningful number**. When such **conversion fails**, JavaScript returns `NaN`, which stands for "_Not a Number_".

- JavaScript treats **booleans as numbers** in mathematical operations: `true` becomes `1`, and `false` becomes `0`.

  ```js
  const result1 = true + 1;
  console.log(result1); // 2
  console.log(typeof result1); // number

  const result2 = false + 1;
  console.log(result2); // 1
  console.log(typeof result2); // number

  const result3 = "Hello" + true;
  console.log(result3); // "Hellotrue"
  console.log(typeof result3); // string
  ```

- JavaScript treats `null` as `0` and `undefined` as `NaN` in mathematical operations.

  ```js
  const result1 = null + 5;
  console.log(result1); // 5
  console.log(typeof result1); // number

  const result2 = undefined + 5;
  console.log(result2); // NaN
  console.log(typeof result2); // number
  ```

&nbsp;

`Note`: JavaScript often performs **type coercion**, _automatically_ converting data types such as numbers, strings, and booleans in sometimes **unexpected ways**.

&nbsp;

## Operator Precedence

Operator precedence determines **the order in which operations are evaluated** in an expression. Think of operator precedence like in **mathematics**, where division and multiplication happen before addition and subtraction.

- Operators with **higher** precedence are evaluated before those with **lower** precedence.

  ```js
  const result = 2 + 3 * 4;
  console.log(result); // 14

  const result = 2 + 6 / 3;
  console.log(result); // 4
  ```

- Similar to mathematics, you can use parentheses `()` around certain parts of your expression to run _first_, **regardless of precedence** rules.

  ```js
  const result = (2 + 3) * 4;
  console.log(result); // 20
  ```

- **Associativity** is what tells JavaScript whether to evaluate operators from **left to right** or **right to left**.
  - For most operators like **addition** and **multiplication**, associativity is **_left to right_**.

    ```js
    const result = 10 - 2 + 3;
    console.log(result); // 11
    ```

  - Some operators, like assignment (`=`), are **right-to-left** associative. This means the right side of the expression gets evaluated first.

    ```js
    let a, b;
    a = b = 5;

    console.log(a); // 5
    console.log(b); // 5
    console.log(a + b); // 10
    ```

  - The exponent operator (`**`) is also **right-to-left** associative.

    ```js
    const result = 2 ** (3 ** 2);
    console.log(result); // 512
    ```

&nbsp;

## increment and Decrement Operators

The increment and decrement operators are represented by `++` and `--`, respectively. They both allow you to adjust the value of a variable by `1`.

- instead of writing something like `x = x + 1` or `x = x - 1`, you can simply use `x++` to add `1`, or `x--` to subtract `1`.
  - it's faster, cleaner, and easier to read.

- **Prefix** & **Postfix**
  - Prefix (`++x`) **increases** the value of the variable **first**, then returns a new value.

    ```js
    let x = 5;

    console.log(++x); // 6
    console.log(x); // 6
    ```

  - Postfix (`x++`) **returns** the current value of the variable **first**, then increases it.

    ```js
    let y = 5;

    console.log(y++); // 5
    console.log(y); // 6
    ```

&nbsp;

`Note`: So, if you **need the updated value right away**, use **prefix**. If you **want the current value first** and you don’t care about the **increment** until **later**, go with **postfix**.

&nbsp;

## Compound Assignment Operators

Compound assignment operators provide a concise **shorthand** for an operation on a variable followed by storing the result in that **same variable**. They combine the **operation and assignment** into a shorter form like `x += y`, which is equivalent to writing `x = x + y` but **without repeating the variable name**.

- The **addition assignment operator** (`+=`) takes the current value of the variable, adds the specified number to it, and then assigns the result back to the variable.

  ```js
  let total = 10;
  total += 5;

  console.log(total); // 15
  ```

  - There's a **subtraction** assignment operator (`-=`)

  - The **multiplication** assignment operator (`*=`)

  - Lastly, there's a **division** assignment operator (`/=`)

- There's a compound assignment operator for every operator in JavaScript. So, apart from the four already mentioned, we also have...
  - **Remainder assignment** operator (`%=`), which divides a variable by the specified number and assigns the remainder to the variable.

  - **Exponent assignment** operator (`**=`), which raises a variable to the power of the specified number and reassigns the result to the variable.

  - **Bitwise AND assignment** operator (`&=`), which performs a bitwise AND operation with the specified number and reassigns the result to the variable.

  - **Bitwise OR assignment** operator (`|=`), which performs a bitwise OR operation with the specified number and reassigns the result to the variable.

&nbsp;

## Booleans, Equality and inequality Operators

Booleans are a data type with only `true` and `false` values. They're useful because they allow you to do something based on some **conditions**.

- To compare two values, you can use either the equality (`==`) or strict equality (`===`) operator. The result of the comparison will be a boolean of either `true` or `false`.

```js
// equality: performs type coercion
console.log(5 == "5"); // true

// strict equality
console.log(5 === "5"); // false

// inequality
console.log(5 != "5"); // false

// strict inequality
console.log(5 !== "5"); // true
```

- Type coercion converts the **string** value to a **number** and then _compares_ the values.

&nbsp;

`Note`: it is considered best practice to **use strict** inequality and equality operators whenever possible, as _they do not perform type coercion_. it checks both **value** and **type**, providing more _predictable_ results.

&nbsp;

## Comparison Operators

Comparison operators allow you to **compare two values** and return a `true` or `false` result. You can then use the result to make a decision or control the flow of your program.

- The greater than operator (`>`), checks if the value on the _left_ is **greater** than the one on the _right_.

  ```js
  let a = 6;
  let b = 9;

  console.log(a > b); // false
  console.log(b > a); // true
  ```

- The greater than or equal operator (`>=`), checks if the value on the _left_ is **either greater than or equal** to the one on the _right_.

  ```js
  let a = 6;
  let b = 9;
  let c = 6;

  console.log(a >= b); // false
  console.log(b >= a); // true
  console.log(a >= c); // true
  ```

- The lesser than operator (`<`) checks if the value on the _left_ is **smaller** than the one on the _right_.

  ```js
  let a = 6;
  let b = 9;

  console.log(a < b); // true
  console.log(b < a); // false
  ```

- The less than or equal operator (`<=`) checks if the value on the _left_ is **smaller than or equal** to the one on the _right_.

  ```js
  let a = 6;
  let b = 9;
  let c = 6;

  console.log(a <= b); // true
  console.log(b <= a); // false
  console.log(a <= c); // true
  ```

&nbsp;

### w/ Equality Operator (`==`)

When comparing `null` and `undefined` using the **equality operator**, JavaScript performs **type coercion**. This means it tries to convert the operands to the same type before making the comparison. In this case, `null` and `undefined` are **considered equal**.

```js
console.log(null == undefined); // true
```

The comparisons below return `false` because `null` and `undefined` are **only equal to each other (and themselves)** when using the **equality operator**.

```js
console.log(null == 0); // false
console.log(null == ""); // false
console.log(undefined == 0); // false
console.log(undefined == ""); // false
```

Tricky AF.

```js
console.log(null > 0); // false
console.log(null == 0); // false
console.log(null >= 0); // true
```

`undefined`, on the other hand, **always converts to `NaN`** in numeric contexts, which makes **all numeric comparisons with `undefined` return `false`**.

```js
console.log(undefined > 0); // false
console.log(undefined < 0); // false
console.log(undefined == 0); // false
```

### w/ Strict Equality Operator (`===`)

However, when using the **strict equality operator**, which checks both value and type **without performing type coercion**, `null` and `undefined` are **not equal**.

```js
console.log(null === undefined); // false
```

&nbsp;

`Note`: Given these nuances, it is generally recommended to **use the strict equality operator when comparing values**, especially when dealing with `null` and `undefined`. This approach **helps avoid unexpected type coercion** and makes your code's behavior more _predictable_.

&nbsp;

## Unary Operators

Unary operators act on a **single operand to perform operations** like **type conversion**, **value manipulation**, or checking certain **conditions**.

- The **unary plus** operator **converts its operand into a number**. If the operand is already a number, it remains unchanged.
  - Unary plus is handy when you want to **make sure** you're working with **a numeric value**.

  ```js
  const str = "42";
  const strToNum = +str;

  console.log(strToNum); // 42
  console.log(typeof str); // string
  console.log(typeof strToNum); // number
  ```

- The **unary negation operator** works the same as plus, except it **negates the value** of the operand. in other words, it **flips the sign** from `+` to a `-`.

  ```js
  const str = "42";
  const strToNegativeNum = -str;

  console.log(strToNegativeNum); // -42
  console.log(typeof str); // string
  console.log(typeof strToNegativeNum); // number
  ```

- The **logical NOT** operator, represented by an exclamation mark (`!`), is another unary operator. it **flips the boolean value** of its operand. So, if the operand is `true`, it becomes `false`, and if it's `false`, it becomes `true`.

  ```js
  let isOnline = true;
  console.log(!isOnline); // false

  let isOffline = false;
  console.log(!isOffline); // true
  ```

- The `void` keyword is a unary operator that **evaluates an expression** and **returns** `undefined`.

  ```js
  const result = void (2 + 2);

  console.log(result); // undefined
  ```

  - `void` is also commonly used in _hyperlinks_ to **prevent navigation**.

    ```js
    <a href="javascript:void(0);">Click Me</a>
    ```

- The `typeof` operator **returns the type** of its operand as a **string**.

  ```js
  const value = "Hello world";

  console.log(typeof value); // string
  ```

- The **bitwise NOT** operator (`~`) **inverts the binary representation of a number**. Computers store numbers in binary format (1s and 0s). The `~` operator **flips every bit**, meaning it changes all **1s to 0s** and all **0s to 1s**.

  ```js
  const num = 5; // The binary for 5 is 00000101

  console.log(~num); // -6
  ```

  - in this example, `5` became `-6` because by applying the `~` operator to `5`, you get `- (5 + 1)`, which equals `-6` due to two's complement representation. Two's complement is a way computers represent negative numbers in binary. You probably won't use the bitwise NOT often unless you're working with low-level programming tasks like **manipulating bits directly**.

&nbsp;

## Bitwise Operators

Bitwise operators in JavaScript are special operators that **work on the binary representation of numbers**.

- A **bit** is the most basic unit of information.
  - it can have only two values: `0` or `1`.

- **Binary** is a **number system** that uses only `0` and `1` to represent all numbers.
  - in binary, each digit represents a **power of** `2`, _starting_ from the **rightmost** digit and _increasing_ as we move **left**.

    ```
    - 10 in binary is 1010

    1              0               1               0
    1*(2**3) = 8   0*(2**2) = 0    1*(2**1) = 2    0*(2**0) = 0   => 8+0+2+0 = 10
    ```

- **Bitwise operators** perform **operations on the binary representation** of numbers.
  - The bitwise **AND** (`&`) operator **returns** a `1` in each bit position for which the corresponding bits of both operands are `1`.

    ```js
    let a = 5; // Binary: 101
    let b = 3; // Binary: 011
    console.log(a & b); // 1 (Binary: 001)
    ```

  - The bitwise **OR** (`|`) operator **returns** a `1` in each bit position for which the corresponding bits of either or both operands are `1`.

    ```js
    let a = 5; // Binary: 101
    let b = 3; // Binary: 011
    console.log(a | b); // 7 (Binary: 111)
    ```

  - The bitwise **XOR** (`^`) operator **returns** a `1` in each bit position for which the corresponding bits of either, but not both, operands are `1`.

    ```js
    let a = 5; // Binary: 101
    let b = 3; // Binary: 011
    console.log(a ^ b); // 6 (Binary: 110)
    ```

  - The bitwise **NOT** (`~`) operator **inverts** all the **bits** of its operand.

    ```js
    let a = 5; // Binary: 101
    console.log(~a); // -6
    ```

    - This might seem surprising, but it's because of how negative numbers are represented in binary using two's complement.

  - The left shift (`<<`) operator **shifts** all bits to the **left** by a specified number of positions.

    ```js
    let a = 5; // Binary: 101
    console.log(a << 1); // 10 (Binary: 1010)
    ```

    - Here, all bits are shifted one position to the left, effectively **multiplying** the number by `2`.

  - The right shift (`>>`) operator **shifts** all bits to the **right**.

    ```js
    let a = 5; // Binary: 101
    console.log(a >> 1); // 2 (Binary: 10)
    ```

    - Here, all bits are shifted one position to the right, effectively **dividing** the number by `2` and rounding down.

&nbsp;

`Note`: Bitwise operators are often used in **low-level programming** and **cryptography**. While they may not be as commonly used in everyday JavaScript programming, understanding them can be beneficial for certain **specialized tasks** and can deepen your understanding of **how computers work at a fundamental level**.

&nbsp;

## Conditional Statements

Conditional statements let you **make decisions** in your JavaScript code. They allow your program to flow in a particular way **based on certain conditions**.

- An `if` statement takes a condition and runs a block of code if that condition is **truthy**. Truthy values are any values that result in `true` when evaluated in a Boolean context.
  - non-empty strings

  - **any other number** than `0` and `-0`

  - arrays

  - objects

  - the boolean `true`

- Falsy values are values that evaluate to `false` in a boolean context.
  - boolean `false`

  - `0` (zero)

  - `""` (empty string)

  - `null`

  - `undefined`

  - `NaN` (Not a Number)

  ```js
  if (null) {
    console.log("This will not run.");
  }

  if ("freeCodeCamp") {
    console.log("This will run.");
  }
  ```

- When a condition is `false`, then you can use an `else` clause:

  ```js
  const age = 15;

  if (age >= 18) {
    console.log("You're eligible to vote");
  } else {
    console.log("You're not eligible to vote"); // You're not eligible to vote
  }
  ```

- When you want to check **multiple conditions**, you can use an `else if` block.

  ```js
  const score = 87;

  if (score >= 90) {
    console.log("You got an A");
  } else if (score >= 80) {
    console.log("You got a B"); // You got a B
  } else if (score >= 70) {
    console.log("You got a C");
  } else {
    console.log("You failed! You need to study more!");
  }
  ```

&nbsp;

## Ternary Operator (`?:`)

The **ternary operator** is a compact way to write **simple if/else statements**.

```js
condition ? expressionIfTrue : expressionIfFalse;
```

```js
const temperature = 30;
const weather = temperature > 25 ? "sunny" : "cool";

console.log(`It's a ${weather} day!`);
```

&nbsp;

## Switch Case

A `switch` statement **evaluates an expression** and matches its value against a series of `case` clauses. When a match is found, the code block associated with that `case` is executed.

```js
switch (expression) {
  case value1:
    // code to be executed if expression === value1
    break;
  case value2:
    // code to be executed if expression === value2
    break;
  default:
  // code to be executed if expression doesn't match any case
}
```

- The `break` statement at the end of each case is **crucial**. it tells the program to **exit the switch block once a matching case has been executed**. Without it, the program would continue executing subsequent cases, a behavior known as "**fall-through**".

### When to Use

`switch` statements are typically used when you're **comparing a single variable against multiple possible values**. They're especially useful when you have **many potential conditions** to check against a **single variable**.

```js
let dayOfWeek = 3;

switch (dayOfWeek) {
  case 1:
    console.log("It's Monday! Time to start the week strong.");
    break;
  case 2:
    console.log("It's Tuesday! Keep the momentum going.");
    break;
  case 3:
    console.log("It's Wednesday! We're halfway there.");
    break;
  case 4:
    console.log("It's Thursday! Almost the weekend.");
    break;
  case 5:
    console.log("It's Friday! The weekend is near.");
    break;
  case 6:
    console.log("It's Saturday! Enjoy your weekend.");
    break;
  case 7:
    console.log("It's Sunday! Rest and recharge.");
    break;
  default:
    console.log("Invalid day! Please enter a number between 1 and 7.");
}
```

- `switch` statements can be more **readable** and **concise** when dealing with **many possible values** for a **single variable**.

- `switch` statements in use **strict comparison** (`===`) by default, which means they **don't perform type coercion**. This can be an advantage in terms of _predictability_ and avoiding subtle _bugs_.

### When Not to Use

`if/else if` statements are **more flexible**. They can evaluate complex conditions and different variables in each clause. This makes them suitable for a wider range of scenarios. Especially with **multiple variables**.

```js
let creditScore = 720;
let annualIncome = 60000;
let loanAmount = 200000;

let eligibilityStatus;

if (creditScore >= 750 && annualIncome >= 80000) {
  eligibilityStatus = "Eligible for premium loan rates.";
} else if (creditScore >= 700 && annualIncome >= 50000) {
  eligibilityStatus = "Eligible for standard loan rates.";
} else if (creditScore >= 650 && annualIncome >= 40000) {
  eligibilityStatus = "Eligible for subprime loan rates.";
} else if (creditScore < 650) {
  eligibilityStatus = "Not eligible due to low credit score.";
} else {
  eligibilityStatus = "Not eligible due to insufficient income.";
}

console.log(eligibilityStatus);
```

&nbsp;

`Note`: `switch` statements **excel at handling multiple possible values for a "single variable"**, while `if/else if` chains offer **more flexibility for complex conditions**.

&nbsp;

## Binary Logical Operators

Binary logical operators help you **evaluate** two expressions and return a result based on their **truthiness**.

### Logical AND (`&&`)

it checks if **both** operands are **true** and returns a result.

- if **both** operands are **truthy**, it _returns_ the **second value**, that is, the one on the **right**:

  ```js
  const result = true && "hello";

  console.log(result); // hello
  ```

- if **either** operand is **falsy**, it _returns_ the **falsy value**:

  ```js
  const result = 0 && 3;

  console.log(result); // 0
  ```

- if **both** operands are **falsy**, it _returns_ the first **falsy value**:

  ```js
  const result = false && 0;

  console.log(result); // false
  ```

- The **logical AND** operator is useful when you want to **check multiple conditions** and ensure that all are **true** before proceeding.

  ```js
  if (2 < 3 && 3 < 4) {
    console.log("The if block runs");
  } else {
    console.log("The else block runs");
  }
  ```

&nbsp;

### Logical OR (`||`)

This operator checks if at least **one** of the operands is **truthy**. if the first operand is **truthy**, it **returns** that value:

```js
const result = "This is truthy" || false;

console.log(result); // This is truthy
```

- if the **first** operand is **falsy** but the **second** is **truthy**, the **second value will be logged** to the console:

  ```js
  const result = 0 || "This is truthy";

  console.log(result); // This is truthy
  ```

- An example:

  ```js
  let userInput;

  if (userInput || "Guest") {
    console.log("A user is present");
  } else {
    console.log("No user detected");
  }
  ```

&nbsp;

### Nullish Coalescing (`??`)

it helps in scenarios where you want to **return** a value **only if** the **first value** is `null` or `undefined`.

```js
const result = null ?? "default";

console.log(result); // default
```

- The nullish coalescing operator is incredibly useful in situations where **`null` or `undefined` are the only values that should trigger a fallback** or default value.

  ```js
  const userSettings = {
    theme: null,
    volume: 0,
    notifications: false,
  };

  let theme = userSettings.theme ?? "light";
  console.log(theme); // light
  ```

`NOTE`: Unlike `||`, it doesn't treat other falsy values (like `0` or `""`) as missing.

&nbsp;

## The Math Object

While basic arithmetic operators can handle simple calculations, JavaScript offers a _built-in_ Math object to tackle more **complex math** challenges.

### `Math.random()`

This method **generates a random floating-point number** between `0` (_inclusive_) and `1` (_exclusive_).

- This means the possible output can be `0`, but it will never actually reach `1`.

  ```js
  const randomNum = Math.random();

  console.log(randomNum);
  // any number between 0 and 1 – 0 inclusive and 1 exclusive
  ```

&nbsp;

### `Math.min()` & `Math.max()`

They both take **a set of numbers** and return the **minimum** and **maximum** value, _respectively_.

```js
const smallest = Math.min(1, 5, 3, 9);
console.log(smallest); // 1

const largest = Math.max(1, 5, 3, 9);
console.log(largest); // 9
```

&nbsp;

### `Math.ceil()` & `Math.floor()`

if you wanted to **round numbers up or down** to the nearest whole integer, you could use the `Math.ceil()` and `Math.floor()` methods.

```js
console.log(Math.ceil(4.3)); // 5

console.log(Math.floor(4.7)); // 4
```

&nbsp;

### `Math.round()`

Math.round() is the **hybrid** of `Math.ceil()` and `Math.floor()`. it **rounds a number** to its nearest integer, **taking the decimal point into account**:

```js
console.log(Math.round(2.3)); // 2
console.log(Math.round(4.5)); // 5
console.log(Math.round(4.8)); // 5
```

- if the decimal point is **less than 5**, the number is **rounded down**.
- And if the decimal point is **5 or greater**, the number is **rounded up**.

&nbsp;

### Random Number Generator

```js
Math.floor(Math.random() * (maximum - minimum) + minimum);
```

Generating a random number between two whole numbers.

```js
const max = 10;
const min = 5;
const randomNum = Math.floor(Math.random() * (max - min + 1)) + min;
console.log(randomNum);

// Generating a random number between 20 and 1
const randomNumBtw1And20 = Math.floor(Math.random() * 20) + 1;
console.log(randomNumBtw1And20);
```

&nbsp;

### `Math.trunc()`

it **removes the decimal part** of a number, returning only the integer portion, **without rounding**.

```js
console.log(Math.trunc(2.9)); // 2
console.log(Math.trunc(9.1)); // 9
```

&nbsp;

### `Math.sqrt()` & `Math.cbrt()`

If you need to get the **square root** or **cube root** of a number, you can use the Math.sqrt() and Math.cbrt() methods, respectively.

```js
console.log(Math.sqrt(81)); // 9
console.log(Math.cbrt(27)); // 3
```

&nbsp;

### `Math.abs()`

if you need to get the **absolute value of a number**, you can use the Math.abs() method. it returns the absolute value of a number, **turning negatives into positives**.

```js
console.log(Math.abs(-5)); // 5
console.log(Math.abs(5)); // 5
```

&nbsp;

### `Math.pow()`

it takes two numbers and **raises the second as the power to the first**.

```js
console.log(Math.pow(2, 3)); // 8
console.log(Math.pow(8, 2)); // 64
```

&nbsp;

## Not a Number (`NaN`)

It's a special value that represents an **unrepresentable** or **undefined** numerical result. `NaN` is a property of the **global object**, and it's also considered a type of **number** in JavaScript, which might seem _counterintuitive_ at first.

- `NaN` is typically the result of operations that should return a number but **cannot produce a meaningful numerical value**.

  ```js
  let result = 0 / 0;
  console.log(result); // NaN
  ```

  - Dividing zero by zero is mathematically **undefined**, so JavaScript returns `NaN`.

- One peculiar property of `NaN` is that **it is not equal to anything**, including _itself_.

  ```js
  console.log(NaN === NaN); // false
  ```

### `isNaN()`

The `isNaN()` function property is used **to determine whether a value is `NaN` or not**. it perform **type coercion** by default which can lead to _unexpected_ results.

```js
console.log(isNaN(NaN)); // true
console.log(isNaN(undefined)); // true
console.log(isNaN({})); // true

console.log(isNaN(true)); // false
console.log(isNaN(null)); // false
console.log(isNaN(37)); // false

console.log(isNaN("37")); // false: "37" is converted to 37
console.log(isNaN("37.37")); // false: "37.37" is converted to 37.37
console.log(isNaN("")); // false: empty string is converted to 0
console.log(isNaN(" ")); // false: string with a space is converted to 0

console.log(isNaN("blabla")); // true: "blabla" is not a number
```

### `Number.isNaN()`

it **does not perform type coercion** before testing. it only returns `true` if the value is exactly `NaN`.

- introduced in **ES6**

```js
console.log(Number.isNaN(NaN)); // true
console.log(Number.isNaN(Number.NaN)); // true
console.log(Number.isNaN(0 / 0)); // true

console.log(Number.isNaN("NaN")); // false
console.log(Number.isNaN(undefined)); // false
console.log(Number.isNaN({})); // false
console.log(Number.isNaN("blabla")); // false
```

- `Number.isNaN()` provides a more reliable way to check for `NaN` values, especially in cases where **type coercion might lead to unexpected results** with the global `isNaN()` function.

### `NaN` Based Error Handling

when dealing with numerical operations or user inputs that should be numbers, it's often necessary to **check for `NaN`** to handle **errors** or **unexpected inputs** gracefully.

```js
let a = 0;
let b = 0;
let result = a / b;

if (Number.isNaN(result)) {
  result = "Error: Division resulted in NaN";
}

console.log(result); // "Error: Division resulted in NaN"
```

&nbsp;

## `parseFloat()` & `parseInt()` Methods

These are two essential methods in JavaScript for **converting strings to numbers**. These methods are particularly useful when dealing with **user input** or **processing data** that comes in _string_ format but needs to be treated as _numerical_ values.

### `parseFloat()`

This method parses a **string** argument and returns a **floating-point** number. it is designed to _extract_ a number from the **beginning** of a string.

```js
console.log(parseFloat("3.14")); // 3.14
console.log(parseFloat("3.14 abc")); // 3.14
console.log(parseFloat("3.14.5")); // 3.14
console.log(parseFloat("abc 3.14")); // NaN
```

### `parseInt()`

This method parses a **string** argument and returns an **integer**. it also starts from the **beginning** of the string, but it **stops at the first non-digit character**.

```js
console.log(parseInt("42")); // 42
console.log(parseInt("42px")); // 42
console.log(parseInt("3.14")); // 3
console.log(parseInt("abc123")); // NaN
```

- They both **ignore leading whitespace**.

  ```js
  console.log(parseFloat("  3.14")); // 3.14
  console.log(parseInt("  42")); // 42
  ```

- They both handle **plus and minus signs** at the beginning of the string.

  ```js
  console.log(parseFloat("+3.14")); // 3.14
  console.log(parseInt("-42")); // -42
  ```

&nbsp;

`Note`: They don't handle all number formats, such as **scientific notation**, directly. For more complex parsing needs, you might need to use additional techniques or libraries.

&nbsp;

## `toFixed()`

This method is a built-in JavaScript function that **formats a number using fixed-point notation**. It's particularly useful when you need to control **the number of decimal places in a number**, especially for displaying **currency** values or when working with **precise measurements**.

- For precise calculations.

- it takes **one optional argument**, which is **the number of digits** to appear after the decimal point. it **returns** a **"string"** representation of the number with the specified number of decimal places.

  ```js
  let num = 3.14159;
  console.log(num.toFixed(2)); // "3.14"
  ```

- The `.toFixed()` method **rounds the number to the nearest value** that can be represented with the specified number of decimal places.

  ```js
  console.log((3.14159).toFixed(3)); // "3.142"
  console.log((3.14449).toFixed(3)); // "3.144"
  console.log((3.1455).toFixed(3)); // "3.146"
  ```

- if you call `.toFixed()` **without arguments**, it defaults to `0` decimal places.

  ```js
  let num = 3.14159;
  console.log(num.toFixed()); // "3"
  ```

- The `.toFixed()` method can be particularly useful when working with **financial calculations** or displaying **prices**.

  ```js
  let price = 19.99;
  let taxRate = 0.08;
  let total = price + price * taxRate;

  console.log("Total: $" + total.toFixed(2)); // "Total: $21.59"
  ```

&nbsp;

## Functions

Functions allow you to write **reusable** and **organized** code. They can take inputs (**parameters**), perform _actions_, and `return` **outputs**. Functions makes your code more **modular**, **easier to maintain**, and more **efficient**.

```js
function greet() {
  console.log("Hello, Jessica!");
}

greet(); // "Hello, Jessica!"
```

- **Parameters** act as **placeholders** for the values that will be passed to the function when it is called.

  ```js
  function greet(name) {
    console.log("Hello, " + name + "!");
  }

  greet("Alice"); // Hello, Alice!
  greet("Nick"); // Hello, Nick!
  ```

- When a function finishes execution, it will always **return a value**. By default, the return value will be `undefined`.

  ```js
  function doSomething() {
    console.log("Doing something...");
  }

  let result = doSomething();
  console.log(result); // undefined
  ```

- if you need your function to return a specific value, then you will need to use the `return` statement.

  ```js
  function calculateSum(num1, num2) {
    return num1 + num2;
  }

  console.log(calculateSum(3, 4)); // 7
  ```

&nbsp;

### Default Parameters

Functions support default parameters, allowing you to **set default values for parameters**.

```js
function greetings(name = "Guest") {
  console.log("Hello, " + name + "!");
}

greetings(); // Hello, Guest!
greetings("Anna"); // Hello, Anna!
```

&nbsp;

## Naming A Function

The function name **should clearly indicate what the function does**.

it is often helpful to **start with a verb**:

```js
function getUserData() {
  /* ... */
}

function calculateTotal() {
  /* ... */
}

function validateInput() {
  /* ... */
}
```

&nbsp;

For **functions that return a `boolean`** often called **predicates**, you can use `is`, `has`, or `can` prefixes:

```js
function isValidEmail(email) {
  /* ... */
}

function hasRequiredFields(form) {
  /* ... */
}
```

&nbsp;

When you have **functions that retrieve data** it's common to start with the word `get`:

```js
function getProductDetails(productId) {
  /* ... */
}

function getUserProfile(userId) {
  /* ... */
}
```

&nbsp;

When you have **functions that set data** it's common to start with the word `set`:

```js
function setUserPreferences(preferences) {
  /* ... */
}

function setPageTitle(title) {
  /* ... */
}
```

&nbsp;

For **event handler functions**, you might _prefix_ with `handle` or _suffix_ with `handler`:

```js
function handleClick() {
  /* ... */
}

function onSubmit() {
  /* ... */
}

function keyPressHandler() {
  /* ... */
}
```

- An event handler is **an action that happens after an event has happened** like a _button click_.

&nbsp;

## Anonymous Function

An anonymous function is a function **without a name** that can be **assigned to a variable**.

```js
const sum = function (num1, num2) {
  return num1 + num2;
};

console.log(sum(3, 4)); // 7
```

&nbsp;

## Arrow Function Expression

```js
const greetings = (name) => {
  console.log("Hello, " + name + "!");
};
```

- if your parameter list only has **one** parameter in it, then you can **remove** the parentheses.

  ```js
  const greetings = (name) => {
    console.log("Hello, " + name + "!");
  };
  ```

- But if your arrow function has **no** parameters, then you **must use the parentheses**.

  ```js
  const greetings = () => {
    console.log("Hello");
  };
  ```

- And if your function body only contains only a **single line of code**, you can **remove** the curly braces.

  ```js
  const greetings = (name) => console.log("Hello, " + name + "!");
  ```

  - if you're using `return` inside the function, you **must use the curly braces**.

    ```js
    const calculateArea = (width, height) => {
      return width * height;
    };

    console.log(calculateArea(5, 3)); // 15
    ```

  - Even if you **remove** that `return` statement, the function will still **implicitly `return`** the calculation.

    ```js
    const calculateArea = (width, height) => width * height;
    ```

&nbsp;

## The `arguments` Object

You can create a _function_ with a number of **parameters**, and call that function with **arguments**.

```js
// function definition
function getSum(num1, num2) {
  return num1 + num2;
}

// function call
getSum(3, 4); // 7
```

- if a function is called with **more arguments than it was defined to accept**, JavaScript will **NOT throw an _error_**, in this case. it will instead **ignore the extra argument**, and only accept the _arguments_ defind by the _function parameter_.

  ```js
  // function definition
  function getSum(num1, num2) {
    return num1 + num2;
  }

  // function call with extra argument
  console.log(getSum(3, 4, 5)); // 7
  ```

&nbsp;

### Variadic Functions

Functions that accept **a variable number of arguments** are known as _variadic functions_.

if you are working with _variadic functions_, then you can utilize the `arguments` object.

```js
function logArgs() {
  for (const arg of arguments) {
    console.log(arg);
  }
}

logArgs(1, 2, 3);
// result:
// 1
// 2
// 3

logArgs("example"); // "example"
```

- This _array-like_ object contains the _values_ of the _arguments_ passed into the _function_.

- And since the `arguments` object is _array-like_, you can access an argument at **a specific index**:

  ```js
  function getArg() {
    return arguments[1];
  }

  console.log(getArg(2, 4, 6)); // 4
  ```

- You can also use the `length` property like this to get the number of _arguments_ the _function_ was called with:

  ```js
  function getArgs() {
    return arguments.length;
  }

  console.log(getArgs("Example")); // 1
  console.log(getArgs("Another", "Example")); // 2
  ```

&nbsp;

Even though the `arguments` object appears to act like a real _array_, it does NOT have _built-in_ Array methods like `includes` or `push`.

To have access to those _methods_, you would need to first convert the _arguments_ object to a real _array_ using something like `slice`, `Array.from()` _or_ the spread operator (`...`)

```js
function hasCat() {
  return [...arguments].includes("cat");
}

console.log(hasCat("dog", "chicken", "cat")); // true
console.log(hasCat("dog", "chicken", "horse")); // false
```

`Note`: While it is possible to work with the `arguments` object for _variadic functions_, **modern JavaScript** applications will normally use **rest parameter syntax**.

&nbsp;

### Rest Parameter Syntax (`...args`)

The `arguments` object is **NOT a real array** so it does NOT support methods like `includes`, `pop` and `push`.

But the **rest parameter** is an `Array` instance. So you can use valid _built-in_ array methods without needing to convert it to a _real array_ first.

This causes this _rest parameter_ to be placed within an `Array` object.

```js
function hasCat(...args) {
  return args.includes("cat");
}

console.log(hasCat("dog", "chicken", "cat")); // true
console.log(hasCat("dog", "chicken", "horse")); // false
```

- You can name this _rest parameter_ whatever you like.

- But the _last parameter_ in the _function_ definition should be like this:

  ```js
  function someFunction(x, y, ...theArgs) {
    // some code here
  }

  function anotherFunction(a, b, ...restOfArgs) {
    // some code here
  }
  ```

  - One **restriction** is that **_function_ definitions can only have one rest parameter**. So the following _example_ here would be considered **invalid**:

    ```js
    // This won't work.

    function badFunction(...args, ...moreArgs) {
      // some code here
    }
    ```

  - Another **restriction** is that the **rest parameter can NOT have a _default value_**.
    - Otherwise a `SyntaxError` will be thrown.

    ```js
    // This won't work, also.

    function badFunction(...args = [1, 2]) {
      // some code here
    }
    ```

  - The next **restriction** is that _trailing commas_(`,`) are **NOT allowed after the rest parameter**:

    `function exampleFunction(a, b, ...restOfArgs, )`

&nbsp;

## Scope

Scope in programming refers to the **visibility and accessibility of variables** in different parts of your code. it determines where variables can be accessed or modified.

### Global Scope

it is the **outermost** scope in a JavaScript program. Variables declared in the global scope are **accessible from anywhere** in your code, including within functions and blocks. These variables are often called **global variables**.

```js
let globalVar = "I'm a global variable";

function printGlobalVar() {
  console.log(globalVar);
}

printGlobalVar(); // "I'm a global variable"
```

- While global variables should be used **sparingly**, as they can lead to **naming conflicts** and make your code **harder to maintain**.

### Local Scope

it refers to variables that are **only accessible within a function**.

```js
function greet() {
  let message = "Hello, local scope!";
  console.log(message);
}

greet(); // "Hello, local scope!"
// console.log(message); // This will throw an error
```

- Local variables help to keep different parts of your code **isolated**, which is especially useful in larger programs.

### Block Scope

A block is any code section **within** curly braces, `{}`, such as in `if` statements, `for` loops, or `while` loops.

```js
if (true) {
  let blockVar = "I'm in a block";
  console.log(blockVar); // "I'm in a block"
}
console.log(blockVar); // This will throw an error
```

- Block scope is a concept introduced with the **let** and **const** keywords in **ES6**.

- Block scoping provides even **finer control** over variable accessibility, helping to prevent errors and make your code **more predictable**.

&nbsp;

## Arrays (`[]`)

in programming, arrays are fundamental data structures used to store collections of elements. An array is an **ordered collection of values**, each identified by a **numeric index**.

- To create an array in JavaScript, you can use square brackets, `[]`, and separate the values with commas (`,`).

  ```js
  let fruits = ["apple", "banana", "orange"];
  ```

- The **values** in a JavaScript array can be of different data types, including **numbers**, **strings**, **booleans**, **objects**, and even **other arrays**.

- One of the key characteristics of arrays is that they are **zero-indexed**, meaning that the **first** element in an array has an index of `0`, the **second** element has an index of `1`, and so on.

  ```js
  let fruits = ["apple", "banana", "orange"];
  console.log(fruits[0]); // "apple"
  console.log(fruits[2]); // "orange"
  ```

- Another key characteristic of arrays in JavaScript is that they are **dynamic**, meaning that their size can change after they are created. You can add or remove elements from an array using various array _methods_, such as `push()`, `pop()`, `shift()`, `unshift()`, `splice()`, and more.

- if you try to access an **index that doesn't exist** in the array, JavaScript will return `undefined`.

  ```js
  let fruits = ["apple", "banana", "cherry"];
  console.log(fruits[3]); // undefined
  ```

&nbsp;

### Naming An Array

For array names consider using **plural nouns** to indicate that the variable contains _multiple items_:

```js
const colors = ["red", "green", "blue"];
const userNames = ["Alice", "Bob", "Charlie"];
```

&nbsp;

### `.length` Property

Arrays in JavaScript have a special length property that **returns the number of elements in the array**.

```js
let fruits = ["apple", "banana", "orange"];
console.log(fruits.length); // 3
```

&nbsp;

### Sparse Array: An Empty Array of Fixed Length

it is _possible_ to have **arrays with empty slots**.

- _Empty slots_ are defined as _slots with nothing in them_.

This is _different_ than an _array_ with the value of `undefined`. These types of arrays are known as **sparse arrays**.

```js
const sparseArray = [1, , , 4];
console.log(sparseArray.length); // 4
```

- in this case even though we only have _two_ defined elements, `1` and `4`, the length is `4` because the highest index (`3`) plus `1` gives us a length of `4`.

&nbsp;

#### Create an empty array of fixed length

There are a few ways to do this in JavaScript but one common method is to use the `Array()` constructor with a **numeric argument**.

The `Array()` constructor can be used with the `new` keyword to create _a new array_.

```js
const emptyArray = new Array(5);
console.log(emptyArray.length); // 5
console.log(emptyArray); // [ , , , , ]
```

- in this example, we create _a new array_ using `Array(5)`. This creates **a sparse array** with a _length_ of `5` where all the slots are _empty_.

&nbsp;

Another way to create an _empty array_ of _fixed length_ is to use the `Array.from()` method with a **length argument**.

_Unlike_ `new Array(n)`, this _method_ creates **an array of the specified length where all elements exist** and have a _value_ of `undefined`.

```js
const fixedLengthArray = Array.from({ length: 5 });
console.log(fixedLengthArray.length); // 5
console.log(fixedLengthArray); // [undefined, undefined, undefined, undefined, undefined]
```

&nbsp;

if you want to create an _array_ of _specific length_ and **fill it with a default value**, you can use the `Array.fill()` _method_.

```js
const filledArray = new Array(3).fill(0);
console.log(filledArray); // [0, 0, 0]
```

- This creates an _array_ of length `3` and _fills_ all elements with the _value_ `0`.
- `Note`: when filling with _objects_, **all slots reference the same object**; if you need **independent copies**, use a **callback** or `Array.from()` _instead_.

  ```js
  const filledIndependentArray = Array.from({ length: 5 }).fill(3);
  console.log(filledIndependentArray); // [ 3, 3, 3, 3, 3 ]
  ```

Creating _arrays_ of _fixed length_ is important for many programming tasks, _especially_ when you need to **initialize arrays for specific algorithms or data structures**.

&nbsp;

### Updating an Array

You can update an element in an array by **assigning a new value to a specific index**.

```js
let fruits = ["apple", "banana", "cherry"];
fruits[1] = "blueberry";
console.log(fruits); // ["apple", "blueberry", "cherry"]
```

- You can also add new elements to an array by **assigning a value to an index that doesn't yet exist**. However, **exercise caution** when doing this. If you assign a value to an index that is much larger than the current length of the array, you will create **undefined elements** for the indices in between, which can lead to unexpected behavior.

  ```js
  let fruits = ["apple", "banana", "cherry"];
  fruits[3] = "date";
  console.log(fruits); // ["apple", "banana", "cherry", "date"]
  ```

&nbsp;

## Basic Array Methods

### `.push()`

The `push()` method is used to add one or more elements to the **end of an array**.

```js
const fruits = ["apple", "banana"];
const newLength = fruits.push("orange");
console.log(newLength); // 3
console.log(fruits); // ["apple", "banana", "orange"]
```

- Declaring an array with the `const` keyword creates a **reference to the array**. While the array itself is **mutable** and can be modified, you _cannot_ reassign a new value to the fruits constant.

  ```js
  const fruits = ["apple", "banana"];
  fruits = ["This", "will", "not", "work"];
  console.log(fruits); // Uncaught TypeError: Assignment to constant variable.
  ```

### `.pop()`

The `pop()` method **removes the last element** from an array and _returns_ that element. it also **modifies the original** array.

```js
let fruits = ["apple", "banana", "orange"];
let lastFruit = fruits.pop();
console.log(fruits); // ["apple", "banana"]
console.log(lastFruit); // "orange"
```

### `.unshift()`

The `unshift()` method adds one or more elements to the **beginning of an array** and _returns_ its new length.

```js
let numbers = [2, 3];
let newLength = numbers.unshift(1);
console.log(numbers); // [1, 2, 3]
console.log(newLength); // 3
```

- it works similarly to `push()`, but **modifies the start** of the array instead of the end.

### `.shift()`

The `shift()` method **removes the first element** from an array and _returns_ that element.

```js
let colors = ["red", "green", "blue"];
let firstColor = colors.shift();
console.log(colors); // ["green", "blue"]
console.log(firstColor); // "red"
```

- it's similar to `pop()`, but it **works at the beginning** of the array instead of the end.

&nbsp;

`Note`: While `push()` and `unshift()` can add multiple elements at once, `pop()` and `shift()` remove only one element at a time.

&nbsp;

## Dimensional Arrays

### 1D Array

A one-dimensional array, often called an _array_, is like **a single row** of boxes.

- Each item in a one-dimensional array is accessed using a **single index**.

  ```js
  let fruits = ["apple", "banana", "cherry", "date"];
  console.log(fruits[2]); // "cherry"
  ```

- Suitable for **linear data** like _lists_ or _sequences_.

### 2D Array

A two-dimensional array is essentially **an array of arrays**. it is used to represent data that has **a natural grid-like structure**, such as a _chessboard_, a _spreadsheet_, or _pixels_ in an image.

- To access an element in a two-dimensional array, you need **two indices**: one for the **row** and one for the **column**.

  ```js
  let chessboard = [
    ["R", "N", "B", "Q", "K", "B", "N", "R"],
    ["P", "P", "P", "P", "P", "P", "P", "P"],
    [" ", " ", " ", " ", " ", " ", " ", " "],
    [" ", " ", " ", " ", " ", " ", " ", " "],
    [" ", " ", " ", " ", " ", " ", " ", " "],
    [" ", " ", " ", " ", " ", " ", " ", " "],
    ["p", "p", "p", "p", "p", "p", "p", "p"],
    ["r", "n", "b", "q", "k", "b", "n", "r"],
  ];

  console.log(chessboard[0][3]); // "Q"
  ```

  - `chessboard` is a _two-dimensional_ array representing a chess game's _initial_ setup.

- invaluable when dealing with more **complex, structured data**.

- in JavaScript, _two-dimensional_ arrays are actually **arrays of arrays**.
  - This means **each element of the outer array is itself an array**.

  - This nested structure allows for great **flexibility** but also requires **careful handling to avoid errors**.

`Note`: Choosing between _one-dimensional_ and _two-dimensional_ arrays depends on **the nature of your data** and **how you need to manipulate it**.

&nbsp;

## Array Destructuring

Array destructuring is a feature in JavaScript that allows you to **extract values from arrays** and **assign them to variables** in a more concise and readable way.

- it provides a **convenient syntax** for unpacking array elements into distinct variables.

- This technique is particularly useful when working with **arrays** and functions that return **multiple values**.

  ```js
  let fruits = ["apple", "banana", "orange"];

  let [first, second, third] = fruits;

  console.log(first); // "apple"
  console.log(second); // "banana"
  console.log(third); // "orange"
  ```

  - it allows for **easy access** to individual elements of the array **without using index notation**.

- it also allows you to **skip elements** you're not interested in by using commas (`,`).

  ```js
  let colors = ["red", "green", "blue", "yellow"];
  let [firstColor, , thirdColor] = colors;

  console.log(firstColor); // "red"
  console.log(thirdColor); // "blue"
  ```

- Another powerful feature of array destructuring is the ability to use **default values**.

  ```js
  let numbers = [1, 2];
  let [a, b, c = 3] = numbers;

  console.log(a); // 1
  console.log(b); // 2
  console.log(c); // 3
  ```

  - if the array has fewer elements than the variables you're trying to assign, you can provide default values.

### The Rest Syntax (`...`)

it allows you to capture the **remaining elements** of an array that haven’t been destructured into a new array.

```js
let fruits = ["apple", "banana", "orange", "mango", "kiwi"];
let [first, second, ...rest] = fruits;

console.log(first); // "apple"
console.log(second); // "banana"
console.log(rest); // ["orange", "mango", "kiwi"]
```

`Note`: The rest syntax **must be the last element** in the destructuring pattern.

&nbsp;

## Reversing a String

Can be accomplished in JavaScript using a combination of string and array methods.

```js
let str = "coding";
let reversed = str.split("").reverse().join("");
console.log(reversed); //gnidoc
```

- `split()`: Splitting the string into an array of individual characters.
  - An empty string (`""`), which splits the string into individual characters.

  - A single space (`" "`), which splits the string wherever spaces occur.
  - A dash (`"-"`), which splits the string at each dash.

  ```js
  let str = "hello";
  let charArray = str.split("");
  console.log(charArray); // ["h", "e", "l", "l", "o"]
  ```

- `reverse()`: Reversing the elements of the array in place.
  - it modifies the original array rather than creating a new one.

  ```js
  let charArray = ["h", "e", "l", "l", "o"];
  charArray.reverse();
  console.log(charArray); // ["o", "l", "l", "e", "h"]
  ```

- `join()`: Joining the reversed array of characters back into a string.
  - it creates and returns a new string by concatenating all the elements in an array, separated by a specified separator string.

  - if you want to join the characters without any separator, you can use an empty string (`""`) as the argument.

  ```js
  let reversedArray = ["o", "l", "l", "e", "h"];
  let reversedString = reversedArray.join("");
  console.log(reversedString); // "olleh"
  ```

`Note`: Strings in JavaScript are immutable, which means you can't directly reverse a string by modifying it.

&nbsp;

## `indexOf` Method

in JavaScript, the `indexOf()` method is useful for finding the **first index of a specific element** within an array.

```js
array.indexOf(element, fromIndex);
```

- `element` represents **the value you want to search** for within the array.

- `fromIndex` parameter is **the position from which the search should start**. This parameter is **optional**.

  ```js
  let fruits = ["apple", "banana", "orange", "banana"];
  let index = fruits.indexOf("banana");
  console.log(index); // 1
  ```

  - if `fromIndex` is not provided, the search **starts from the beginning** of the array.

- if you want to start looking for an item **after a specific index**, then you can pass the **second argument**.

  ```js
  let colors = ["red", "green", "blue", "yellow", "green"];
  let index = colors.indexOf("green", 3);
  console.log(index); // 4
  ```

- if the element is **not found**, then it will return `-1`.

  ```js
  let fruits = ["apple", "banana", "orange"];
  let index = fruits.indexOf("grape");
  console.log(index); // -1
  ```

&nbsp;

## `splice()` Method

it allows you to **add or remove elements from any position** in an array. The return value for the `splice()` method will be an array of the items removed from the array. if nothing was removed, then an _empty array_ will be returned.

```js
array.splice(startIndex, itemsToRemove, item1, item2);
```

- it **mutates the original** array.

- `startIndex` specifies the **index at which to begin** modifying the array.

- `itemsToRemove` is an **optional** parameter indicating **how many elements to remove**.

  ```js
  let fruits = ["apple", "banana", "orange", "mango", "kiwi"];
  let removed = fruits.splice(2, 2);

  console.log(fruits); // ["apple", "banana", "kiwi"]
  console.log(removed); // ["orange", "mango"]
  ```

  - if `itemsToRemove` is **omitted**, it will **remove all elements** from `startIndex` to the end of the array.

- (`item1`, `item2`, and so on) are the **elements to be added** to the array, beginning at the `startIndex`.

  ```js
  let colors = ["red", "green", "blue"];
  colors.splice(1, 0, "yellow", "purple");

  console.log(colors); // ["red", "yellow", "purple", "green", "blue"]
  ```

  - (`0`) means **no elements are removed** before insertion.

- You can also use `splice()` to **simultaneously remove and add** elements.

  ```js
  let numbers = [1, 2, 3, 4, 5];
  numbers.splice(1, 2, 6, 7, 8);

  console.log(numbers); // [1, 6, 7, 8, 4, 5]
  ```

- if you need to keep the original array unchanged, you should **create a copy** before using `splice()`.

  ```js
  let original = [1, 2, 3, 4, 5];
  let copy = [...original];
  copy.splice(2, 1, 6);

  console.log(original); // [1, 2, 3, 4, 5]
  console.log(copy); // [1, 2, 6, 4, 5]
  ```

- One common use case for `splice()` is to **remove a single element** from an array when you know its index.

  ```js
  let fruits = ["apple", "banana", "orange", "mango"];
  let indexToRemove = fruits.indexOf("orange");
  if (indexToRemove !== -1) {
    fruits.splice(indexToRemove, 1);
  }

  console.log(fruits); // ["apple", "banana", "mango"]
  ```

- Another common use case for `splice()` is to clear an array by **removing all elements**.

  ```js
  let array = [1, 2, 3, 4, 5];
  array.splice(0);

  console.log(array); // []
  ```

in conclusion, the `splice()` method is a **versatile way for modifying arrays** in JavaScript. it allows for **precise control** over adding and removing elements from any position in an array.

While `splice()` is powerful, it's worth noting that **for very large arrays, it can be less efficient** than other methods, especially when modifying the beginning of the array. This is because `splice()` may need to shift all _subsequent_ elements. in such cases, if you're only adding or removing elements at the end of the array, methods like `push()`, `pop()`, `unshift()`, and `shift(`) might be more appropriate.

&nbsp;

## `includes()` Method

A simple and efficient way to **check if an array contains a specific value** without needing to know its exact position. it **returns** a _boolean_ value that might be `true` or `false`.

```js
let fruits = ["apple", "banana", "orange", "mango"];
console.log(fruits.includes("banana")); // true
console.log(fruits.includes("grape")); // false
```

- The `includes()` method is **case-sensitive** when dealing with strings.

  ```js
  let fruits = ["apple", "banana", "orange"];
  console.log(fruits.includes("banana")); // true
  console.log(fruits.includes("Banana")); // false
  ```

- The `includes()` method can also accept an _optional_ **second parameter** that specifies **the position in the array to start the search**.

  ```js
  let numbers = [10, 20, 30, 40, 50, 30, 60];
  console.log(numbers.includes(30, 3)); // true
  console.log(numbers.includes(30, 6)); // false
  ```

- The `includes()` method uses the **strict equality comparison** (`===`), which means it can **distinguish between different types**.

  ```js
  let mixedArray = [1, "2", 3, "4", 5];
  console.log(mixedArray.includes(2)); // false
  console.log(mixedArray.includes("2")); // true
  ```

&nbsp;

## Shallow Copy

A shallow copy of an array is a new array that **has the same items as the original**. Shallow copies are helpful when you need to **modify the top-level structure**, such as **adding**, **removing**, or **reordering** elements, **without modifying the original** array or the inner array.

- if the array only **contains primitive values** like _numbers_ or _strings_, the **new array is completely separate**.

- But **if the array contains other arrays inside**, both the original and the copy have references to the same inner arrays. This means that if you change something inside a **shared inner array**, you will see that **change in both arrays**.

### w/ `concat()` Method

This method **creates a new array by merging two or more** arrays.

- When used with a **single array**, it effectively **creates a shallow copy**.

```js
const originalArray = [1, 2, 3];
const copyArray = [].concat(originalArray);

console.log(copyArray); // [1, 2, 3]
console.log(copyArray === originalArray); // false
```

### w/ `slice()` Method

When called **without arguments**, it **returns a shallow copy** of the entire array.

```js
const originalArray = [1, 2, 3];
const copyArray = originalArray.slice();

console.log(copyArray); // [1, 2, 3]
console.log(copyArray === originalArray); // false
```

### w/ Spread Operator (`...`)

it provides a **concise way to create shallow copies** of arrays.

```js
const originalArray = [1, 2, 3];
const copyArray = [...originalArray];

console.log(copyArray); // [1, 2, 3]
console.log(copyArray === originalArray); // false
```

&nbsp;

## Objects

An object is a fundamental data structure that allows you to **store and organize related data and functionality**.

You can think of an object as a container that holds various pieces of information, much like a filing cabinet holds different folders and documents. These pieces of information are called **properties**, and they consist of a name (or **key**) and a **value**.

```js
const exampleObject = {
  propertyName: value,
};
```

**Objects** are incredibly versatile and form the **backbone of JavaScript**. in fact, **almost everything in JavaScript is an object** or can be treated as one. This includes _arrays_, _functions_, and even primitive data types like _strings_ and _numbers_ when used in certain ways. This **object-centric** nature of JavaScript is one of the reasons it's such a flexible and powerful language.

```js
const person = {
  name: "Alice",
  age: 30,
  city: "New York",
};
```

- Objects can **contain** not just simple values like _strings_ and _numbers_, but also **arrays**, or **other objects**.

&nbsp;

`Note`: Accessing a **non-existent** property on an object returns `undefined`.

&nbsp;

### Accessing Object Properties

- **Dot Notation** (`.`) is the most common and straightforward way to access object properties.

  ```js
  const person = {
    name: "Alice",
    age: 30,
    city: "New York",
  };

  // objectName.propertyName
  console.log(person.name); // Alice
  console.log(person.age); // 30
  ```

  - Dot notation is **concise** and **easy to read**, making it the preferred choice when you know the exact name of the property you want to access and that name is a **valid JavaScript identifier** (meaning it **doesn't start** with a _number_ and **doesn't contain** _special characters_ or _spaces_).

- **Bracket notation** (`[]`), on the other hand, allows you to **access object properties using a string inside square brackets**.

  ```js
  const oddObject = {
    "1stProperty": "Hello",
    "property with spaces": "World",
  };

  console.log(oddObject["1stProperty"]); // Hello
  console.log(oddObject["property with spaces"]); // World
  ```

  Bracket notation is **more flexible** than dot notation because it allows you to **use property names that aren't valid JavaScript identifiers**.
  - Another advantage of bracket notation is that it allows you to **use variables to access properties** dynamically.

    ```js
    const person = {
      name: "Alice",
      age: 30,
      city: "Wonderland",
    };

    let propertyName = "city";
    console.log(person[propertyName]); // Wonderland
    ```

&nbsp;

### Accessing Properties from Nested Objects and Arrays in Objects

Accessing properties from nested objects involves using the **dot notation** or **bracket notation**, much like accessing properties from simple objects. However, you'll need to **chain** these accessors to **drill down** into the nested structure.

```js
const person = {
  name: "Alice",
  age: 30,
  contact: {
    email: "alice@example.com",
    phone: {
      home: "123-456-7890",
      work: "098-765-4321",
    },
  },
};

console.log(person.contact.phone.work); // "098-765-4321"
console.log(person["contact"]["phone"]["work"]); // "098-765-4321"
```

- Accessing data where **one of the object properties has the value of an array**.

  ```js
  const person = {
    name: "Alice",
    age: 30,
    addresses: [
      { type: "home", street: "123 Main St", city: "Anytown" },
      { type: "work", street: "456 Market St", city: "Workville" },
    ],
  };

  console.log(person.addresses[1].city); // "Workville"
  ```

&nbsp;

### Remove Properties from an Object

- `delete` Operator

  ```js
  const person = {
    name: "Alice",
    age: 30,
    job: "Engineer",
  };

  delete person.job;

  console.log(person.job); // undefined
  ```

- **Destructuring Assignment w/ Rest Parameters**: This approach **doesn't delete** the property, but **it creates a new object without the specified properties**.

  ```js
  const person = {
    name: "Bob",
    age: 25,
    job: "Designer",
    city: "New York",
  };

  const { job, city, ...remainingProperties } = person;

  // { name: "Bob", age: 25 }
  console.log(remainingProperties);
  ```

&nbsp;

### Check if an Object Has a Property

- `hasOwnProperty()` method **returns a boolean** indicating whether the object has the specified property as its _own_ property.

  ```js
  const person = {
    name: "Alice",
    age: 30,
  };

  console.log(person.hasOwnProperty("name")); // true
  console.log(person.hasOwnProperty("job")); // false
  ```

  - This method is considered **unsafe**!

- `Object.hasOwn()` method is the modern, **recommended** way to check if an object has a property as its own (_not inherited_).

  ```js
  const person = {
    name: "Alice",
    age: 30,
  };

  // Object.hasOwn(object, propertyName)
  console.log(Object.hasOwn(person, "name")); // true
  console.log(Object.hasOwn(person, "job")); // false
  ```

  - `Object.hasOwn()` only checks if the property exists — **it doesn't care about the property's value**. it **returns true** even when the value is `0`, `false`, `null`, or `undefined`.

    ```js
    const user = {
      username: "coder123",
      score: 0,
      isActive: false,
      nickname: null,
    };

    // Object.hasOwn() correctly reports these all exist
    console.log(Object.hasOwn(user, "score")); // true  (value is 0, but property exists)
    console.log(Object.hasOwn(user, "isActive")); // true  (value is false, but property exists)
    console.log(Object.hasOwn(user, "nickname")); // true  (value is null, but property exists)
    console.log(Object.hasOwn(user, "email")); // false (property was never added)

    // Danger! Using if() directly gives wrong results for falsy values
    if (user.score) {
      console.log("Has score"); // This will NOT print even though score exists!
    }

    // Safe! Object.hasOwn() gives correct result
    if (Object.hasOwn(user, "score")) {
      console.log("Has score:", user.score); // Has score: 0
    }
    ```

- `in` Operator: Like `hasOwnProperty()`, the `in` operator will return true if the property exists on the object.

  ```js
  const person = {
    name: "Bob",
    age: 25,
  };

  console.log("name" in person); // true
  ```

- **Check Against** `undefined`: This approach can be useful, but **it has limitations**. This method can give **false negatives** if a property _explicitly_ has the value `undefined`.

  ```js
  const car = {
    brand: "Toyota",
    model: "Corolla",
    year: 2020,
  };

  console.log(car.brand !== undefined); // true
  console.log(car.color !== undefined); // false
  ```

&nbsp;

## Functions vs. Object Methods

in JavaScript, functions and object methods are both **ways to encapsulate reusable code**, but they have some _key_ differences in **how they are defined, invoked, used, and the context in which they operate**.

As you already know: **Functions** are reusable blocks of code that perform a specific task.

```js
function greet(name) {
  return "Hello, " + name + "!";
}
console.log(greet("Alice")); // "Hello, Alice!"
```

&nbsp;

### Object Methods

Object methods are **functions that are associated with an object**. They are **defined as properties of an object** and **can access and manipulate the object's data**.

```js
const person = {
  name: "Bob",
  age: 30,
  sayHello: function () {
    return "Hello, my name is " + this.name;
  },
};

console.log(person.sayHello()); // "Hello, my name is Bob"
```

- Regular functions have their own scope, but they don't have a _built-in_ reference to any particular object. **Methods are bound to their object** and **can access its properties and other methods** using `this` keyword.

- Methods are **associated with objects**, while functions are **standalone**. in other words, methods are basically functions who got married.)

&nbsp;

`Note`: A key point to note is that, **methods help in organizing code into logical objects**, while **functions are used for more general, reusable code**.

&nbsp;

## The `Object()` Constructor

in JavaScript, a constructor is **a special type of function used to create and initialize objects**. it is invoked with the `new` keyword and can initialize properties and methods on the newly created object.

```js
new Object();
```

- The `Object()` constructor creates a new empty object.

- The `Object()` constructor can be used with or without the `new` keyword.

When called as a function **without** the `new` keyword, it **behaves differently** depending on the _type_ of value passed to it.

```js
const num = 42;
const numObj = Object(num); // Creates an object wrapper for the number

console.log(numObj);
console.log(typeof numObj); // "object"
```

- This is called objectifying a number.)

What happens if we try to pass `null` or `undefined` to the `Object()` constructor?

```js
const newObj = new Object(undefined);
console.log(newObj); // {}
```

Another use case for the `Object()` constructor is when you're working with a value of **unknown type** and you need to **ensure it's an object**.

```js
function toObject(value) {
  if (value === null || value === undefined) {
    return {};
  }

  if (typeof value === "object") {
    return value;
  }

  return Object(value);
}

console.log(toObject(null));

console.log(toObject(true));

console.log(toObject([1, 2, 3]));
```

- Arrays are special types of objects.

&nbsp;

`Note`: Most of the time you will **not be using the `Object()` constructor to create new objects** because you will be using **object literal syntax** instead (e.g., `const objectLiteral = { name: "Beau" }`). it is generally used to create an **object wrapper for a primitive value**.

&nbsp;

## JSON (JavaScript Object Notation)

A lightweight, text-based **data format** that is commonly used to **exchange data between a server and a web application**.

```js
{
  "name": "Alice",
  "age": 30,
  "isStudent": false,
  "list of courses": ["Mathematics", "Physics", "Computer Science"]
}
```

JSON uses _key-value_ pairs to store information and each pair is separated by a comma(`,`). **Each key must be wrapped in double quotes** (`""`), otherwise you will get an **error**!

JSON is a versatile format that can store **many data types**, including arrays and nested objects. By using **dot notation**(`.`) or **bracket notation** (`[]`), you can easily access the values stored within a JSON object.

- Machine-parseable & human-readable

- Language-independent

&nbsp;

### `JSON.stringify()`

it is used to **convert a JavaScript object into a JSON string**.

This is useful when you want to **store or transmit data in a format that can be easily shared** or transferred between systems.

```js
const user = {
  name: "John",
  age: 30,
  isAdmin: true,
};

const jsonString = JSON.stringify(user);
console.log(jsonString); // "{"name":"John","age":30,"isAdmin":true}"
```

- The `JSON.stringify()` method also accepts an **optional parameter** called a **replacer**, which can be a _function_ or an _array_. This parameter specifies **which properties are to be stringified**.
  - The result will be **a stringified object containing only the specified properties**.

  ```js
  const developerObj = {
    firstName: "Jessica",
    isAwesome: true,
    isMusician: true,
    country: "USA",
  };

  console.log(JSON.stringify(developerObj, ["firstName", "country"]));
  // result: {"firstName":"Jessica","country":"USA"}
  ```

- **Another optional parameter** for the `JSON.stringify()` method would be the **spacer** parameter. This allows you to **control the spacing for the stringified result.**

  ```js
  const developerObj = {
    firstName: "Jessica",
    isAwesome: true,
    isMusician: true,
    country: "USA",
  };

  console.log(JSON.stringify(developerObj, null, 2));

  /* result
  {
    "firstName": "Jessica",
    "isAwesome": true,
    "isMusician": true,
    "country": "USA"
  }
  */
  ```

&nbsp;

### `JSON.parse()`

it **converts a JSON string back into a JavaScript object**.

This is _useful_ when you retrieve JSON data from a web server or from localStorage and you need **to manipulate the data in your application**.

```js
const jsonString = '{"name":"John","age":30,"isAdmin":true}';
const userObject = JSON.parse(jsonString);
console.log(userObject);

// Result:
// { name: 'John', age: 30, isAdmin: true }
```

- This allows you to work with the data in your program as a normal JavaScript object, making it easier to manipulate and use.

&nbsp;

## Optional Chaining Operator (`?.`)

it **safely accesses nested properties** and _returns_ `undefined` instead of throwing an **error** if a _value_ is _missing_.

it is like a **safety net for working with objects** that might have _missing_ parts.

```js
// w/o `?.`
const person = {
  name: "Alice",
  age: 30,
};

console.log(person.address.street); // This will throw an error!

// w/ `?.`
const user = {
  name: "John",
  profile: {
    email: "john@example.com",
    address: {
      street: "123 Main St",
      city: "Somewhere",
    },
  },
};

console.log(user?.profile?.address?.street); // "123 Main St"
console.log(user?.profile?.phone?.number); // undefined
```

By using the optional chaining operator, we are telling JavaScript to **only continue with the operation if the object** (or the **value** before the `?.`) **exists** and is _not_ `null` or `undefined`.

- if the value before the `?.` is `null` or `undefined`, JavaScript _returns_ `undefined` rather than attempting to proceed with the operation and throwing an **error**.

&nbsp;

## Object Destructuring

it allows you to **extract values from objects and assign them to variables** in a more _concise_ and _readable_ way.

- introduced in ES6 (ECMAScript 2015)

```js
const person = { name: "Alice", age: 30, city: "New York" };

const { name, age } = person;

console.log(name); // Alice
console.log(age); // 30
```

You can **assign the extracted values to variables with different names**. This is particularly useful when you're working with objects that have **property names that might conflict with existing variables** or when you want to use a different _name_.

```js
let person = { name: "Alice", age: 30, city: "New York" };

let { name: personName, age: personAge } = person;

console.log(personName); // Alice
console.log(personAge); //  30
```

Object destructuring also allows you to set **default values**. If a property doesn't exist in the object you're destructuring, you can specify a **fallback** value.

```js
let person = { name: "Alice", age: 30, city: "New York" };
let { name, age, country = "Unknown" } = person;

console.log(country); // Unknown
```

Another common case is **nested object destructuring**. You can destructure properties nested inside other objects by using another set of braces (`{}`).

```js
const recipe = {
  name: "Chocolate Cake",
  ingredients: {
    flour: "2 cups",
    sugar: "1 cup",
  },
};

// Extract `flour` from `ingredients`
const {
  ingredients: { flour },
} = recipe;

console.log(flour); // "2 cups"

// it is same as doing this:
const flour = recipe.ingredients.flour;
console.log(flour); // "2 cups"
```

**Shorthand notation** in object destructuring: When you're creating objects, **especially when the property names match variable names**, you can use a **shorthand syntax**.

```js
let name = "Bob";
let age = 25;

let person = { name, age };

console.log(person); // { name: "Bob", age: 25 }
```

- This shorthand notation is particularly useful when you're **returning objects from functions** or **creating objects with multiple properties**.

  ```js
  function createPerson(name, age) {
    return { name, age };
  }

  let person = createPerson("Charlie", 35);
  console.log(person); // { name: "Charlie", age: 35 }
  ```

&nbsp;

## Loops

Loops in programming are used to **repeat a block of code multiple times**.

- A **nested loop** is when you place one loop inside of another.

- An **iteration** is a single pass through the loop.

&nbsp;

### Naming iterator variables & loops

When naming iterator variables and loops, it is common to _use single letters_ like `i`, `j`, or `k`, but for **nested loops** or more _complex iterations_ more **descriptive names can be helpful**:

```js
for (let i = 0; i < array.length; i++) {
  /* ... */
}

for (let studentIndex = 0; studentIndex < students.length; studentIndex++) {
  /* ... */
}
```

&nbsp;

### `for` Loop

```js
for (initialization; condition; increment or decrement) {
  // code block to be executed
}
```

- The `initialization` statement is **executed before** the loop starts.
  - it is typically used to initialize a **counter** variable.
    - A counter variable is a variable that is used **to keep track of how many times the loop has run**.

- The `condition` statement is **evaluated before each iteration** of the loop.
  - if the condition is `true`, the code block inside the loop is executed.

  - if the condition is `false`, the loop stops and you move on to the next block of code.
    - The loop runs until the condition is `false`.

- The last part of the loop is the `increment/decrement` statement which is **executed after each iteration** of the loop.
  - it is typically used to **increment or decrement the counter** variable.

```js
for (let i = 0; i < 5; i++) {
  console.log(i);
}
```

&nbsp;

`Note`: You should be careful **NOT to create a condition that is always `true`**. Because if you do, _the loop will run forever_ and your program will _crash_! This is known as an **infinite loop**.

&nbsp;

### `for...of` Loop

A `for...of` loop is used when you need to **loop over values from an iterable**, like _arrays_ or _strings_.

- Easy to read & concise.

```js
for (variable of iterable) {
  // code block to be executed
}
```

- The `variable` represents the **current value of the iterable** that is being looped over.
  - if you have **an array of numbers**, the `variable` would be the **current number** in the _array_.

  - if you have a **string**, the `variable` would be the **current character** in the _string_.

```js
// array
let arrOfItems = [1, 2, 3, 4, 5, 6, "idk", "wtf", "hi!"];

for (let everyItem of arrOfItems) {
  console.log(everyItem);
}
```

```js
// string
let hello = "hello";

for (let everyChar of hello) {
  console.log(everyChar);
}
```

```js
// array of objects
let arrayOfObjs = [
  { name: "Agricultural Humans", age: 12026 },
  { name: "Modern Humans", age: 300000 },
  { name: "Earth", age: "~4.54 Billion" },
  { name: "Aliens", age: null },
  { name: "Existence", age: "~13.8 Billion" },
];

for (let object of arrayOfObjs) {
  console.log(`${object.name}: ${object.age} Years.`);
}
```

&nbsp;

### `for...in` Loop

A `for...in` loop is best used when you need to **loop over the properties of an _object_**.

- This loop will **iterate over all enumerable properties of an object**, including _inherited_ properties and _non-numeric_ properties.
  - An _inherited_ property is a property that is **inherited from the object's prototype chain**.

  - A _non-numeric_ property is a property that is **not a number** or **a string that can be converted to a number**.

```js
for (variable in object) {
  // code block to be executed
}
```

- The `variable` represents the **current property of the object** that is being looped over.

```js
let person = {
  name: "John",
  age: 30,
  address: {
    street: "123 Main St",
    city: "Anytown",
    state: "CA",
  },
};

for (let prop in person) {
  console.log(person[prop]);
}
```

```js
// accessing nested object properties
let person = {
  name: "John",
  age: 30,
  address: {
    street: "123 Main St",
    city: "Anytown",
    state: "CA",
  },
};

function isObject(obj) {
  return typeof obj === "object" && !Array.isArray(obj) && obj !== null;
}

for (let prop in person) {
  if (isObject(person[prop])) {
    for (let nestedProp in person[prop]) {
      console.log(person[prop][nestedProp]);
    }
  } else {
    console.log(person[prop]);
  }
}
```

- Due to a historical **bug** in JavaScript, `typeof null` returns `'object'`. So we want to also exclude `null` values from the check.

it is **NOT recommended** to use a `for...in` loop to loop over the elements of an **array**. instead, use a `for...of` loop or other **array methods** like `forEach`, `map`, `filter`, and `reduce`.

&nbsp;

## `while` Loop

A `while` loop will **run a block of code as long as the condition is `true`**.

- it is useful when you do not know how many times you need to run the block of code.

```js
while (condition) {
  // code block to be executed
}
```

- The `condition` is **checked before the block of code is executed**.
  - if the condition is `false`, the block of code will not be _executed_.

```js
let counter = 0;
while (counter < 6) {
  console.log(counter);
  counter++;
}
```

&nbsp;

### `do...while` Loop

The key _difference_ between a `do...while` loop and a `while` loop is that the `do...while` loop will **execute the block of code at least once** before checking the _condition_.

```js
do {
  // code block to be executed
} while (condition);
```

- if the condition is `true`, the block of code will continue executing.

- if the condition is `false`, the block of code will stop executing.

```js
let counter = 0;
do {
  console.log(counter);
  counter++;
} while (counter < 6);
```

&nbsp;

## `break` & `continue` Statements

A `break` statement is used to **exit a loop early**.

```js
for (let i = 0; i < 10; i++) {
  if (i === 5) {
    break;
  }
  console.log(i);
}
```

A `continue` statement is used to **skip the current iteration** of a loop and **move to the next one**.

```js
for (let i = 0; i < 10; i++) {
  if (i === 5) {
    continue;
  }
  console.log(i);
}
```

- The output of this code will print the numbers `0`, `1`, `2`, `3`, `4`, `6`, `7`, `8`, and `9`.
  - The number `5` is **skipped because of the `continue` statement**.

&nbsp;

**Use labels to** specify which loop you want to `break` or `continue`.

- This is useful when you have **nested loops** and you want to **control the flow of the outer loop from within the inner loop**.

```js
outerLoop: for (let i = 0; i < 3; i++) {
  innerLoop: for (let j = 0; j < 3; j++) {
    if (i === 1 && j === 1) {
      break outerLoop;
    }
    console.log(`i: ${i}, j: ${j}`);
  }
}
```

- This will exit both the inner and outer loops.

&nbsp;

## The String Object (String Constructor)

```js
const greetingObject = new String("Hello, World!");

console.log(typeof greetingObject); // "object"
```

One key difference between a **string object** and a **string primitive** is how it relates to **memory** and **performance**.

- String **primitives** are **lighter** and **more memory efficient**, while string **objects** provide **additional properties** and **methods**.

When you use the `length` property on a string _primitive_, JavaScript temporarily **wraps the string primitive in a string object**, to perform the operation.

- This is why you can use the `length` property and the different methods like `repeat()`, `concat()`, and `slice()`.
  - These types of methods and properties are referred to as **instance methods**, **instance properties**, and **static methods**.

&nbsp;

When the `String()` constructor is called as a _function_, **without** the `new` keyword, then the return value will be the _primitive_ **string** type.

- At times, you will be using the `String()` constructor to **convert other data types to string** data type.

```js
const myStr = String(69);
console.log(myStr); // "69"

console.log(typeof myStr); // "string"
```

&nbsp;

## Number Constructor

The `Number()` constructor is used to create **a number object**.

The number object contains a few helpful **properties** and **methods** like the `isNaN` and the `toFixed` method.

```js
const myNum = new Number("34");
console.log(typeof myNum); // "object"
```

&nbsp;

When the `Number()` constructor is called as a _function_, **without** the `new` keyword, then the return value will be the _primitive_ **number** type.

- Most of the time, you will be using the `Number()` constructor to **convert other data types to a number** data type.

```js
const myNum = Number("100");
console.log(myNum); // 100

console.log(typeof myNum); // number
```

- if you try to call the `Number()` constructor through an **empty string** then the result will be the number `0`.

  ```js
  const num = Number("");
  console.log(num); // 0
  ```

- if you try to pass in a **"string"** with random characters, then the r*esult* will be `NaN`.

  ```js
  const num = Number("random");
  console.log(num); // NaN
  ```

- When working with **booleans**, `true` returns `1`, and `false` returns `0`.

  ```js
  const boolTrue = Number(true);
  const boolFalse = Number(false);

  console.log(boolTrue); // 1
  console.log(boolFalse); // 0
  ```

- if you pass in `null`, the result will be `0`, and if you pass `undefined`, the result will be `NaN`.

  ```js
  const undefinedNum = Number(undefined);
  const nullNum = Number(null);

  console.log(undefinedNum); // NaN
  console.log(nullNum); // 0
  ```

- An _empty array_(`[]`) will return `0`. An **array with a single number** will _return_ that **number**. An **array with multiple numbers** returns `NaN`. And an **array with string(s)** will also return `NaN`.

  ```js
  const emptyArr = Number([]);
  const arrOneNum = Number([7]);
  const arrMultiNum = Number([7, 36, 12]);
  const arrStr = Number(["str1"]);
  const arrMultiStr = Number(["str1", "str2"]);

  console.log(emptyArr); // 0
  console.log(arrOneNum); // 7
  console.log(arrMultiNum); // NaN
  console.log(arrStr); // NaN
  console.log(arrMultiStr); // NaN
  ```

- When working with **objects**, the result is **always** `NaN`.

  ```js
  const obj1 = Number({});
  const obj2 = Number({ 2: 2 });
  const obj3 = Number({ key: "val" });
  const obj4 = Number({ key: true });

  console.log(obj1); // NaN
  console.log(obj2); // NaN
  console.log(obj3); // NaN
  console.log(obj4); // NaN
  ```

in conclusion, you'll mostly use the `Number()` constructor for **type coercion**, more than creating a number or _a number object_.

&nbsp;

## Linters and Formatters

in the world of software development maintaining **clean**, **consistent** and **error-free code** is _important_. This is where _linters_ and _formatters_ come into play.

- These tools are essential for developers to ensure **code quality** and **consistency** across projects and teams.

&nbsp;

### Linters

A linter is **a static code analysis tool that flags programming errors, bugs, stylistic errors, and suspicious constructs**.

- `ESLint` for JavaScript

&nbsp;

Linters help **catch potential errors before runtime**.

- For example, a linter might _flag the use of undefined variable_ or _a function being called with the wrong number of arguments_.

&nbsp;

Linters also **enforce coding standards and best practices**.

- This might include _rules about indentation_, the use of _semicolons_, or the maximum allowed _line length_.

&nbsp;

Lastly, they help maintain consistency across a codebase especially when multiple developers are working on the same project.

`P.S.` The term **lint** comes from a Unix utility that examines C language source code.

&nbsp;

### Formatters

Formatters are tools that **automatically format your code to adhere to a specific style guide**.

- `Prettier`

While **linters** can _often_ **autofix** some issues, **formatters** are specifically designed to r**ewrite your code to match a predetermined style**.

Formatters ensure **a consistent code style across an entire project** or team _regardless of individual developer preferences_.

They also _save time and mental energy_ that would otherwise be spent on _manual formatting_.

Lastly, they can make code reviews _more efficient_ by eliminating discussions about _code style_.

&nbsp;

Both _linters_ and _formatters_ can be integrated into your _development workflow_ in various ways.

- They can be included in your **build process** or added as **plugins** to your _text editor_ or IDE providing _real-time feedback_ as you code.

Using _linters_ and _formatters_ together can significantly improve _code quality_ and _consistency_.

- For example, you might use `ESLint` to catch _potential errors_ and enforce certain coding practices, and then use `Prettier` to handle all _formatting_ tasks.

&nbsp;

Many development teams **set up these tools as part of their project configuration** often with **pre-commit hooks** that run the _linter_ and _formatter_ before allowing code to be _committed_.

- This ensures that all code in the repository meets the teams standards for quality and style.

&nbsp;

in summary, _linters_ and _formatters_ are powerful tools that help maintain _code quality_, _catch potential errors_ early, and _ensure consistency across codebases_.

By automating these aspects of _code review_ they allow developers to focus more on _solving problems_ and less on debating _code style_.

&nbsp;

## Memory Management

When you run a **program**, it **needs memory** to store all the _information_ it is working with.

- This includes _variables_, _functions_, _objects_, basically everything your code _creates_ and _uses_.

_Memory management_ is **the process of controlling memory**, **allocating** it when _needed_, and **freeing** it up when it is _no longer needed_.

in some programming languages, developers have to **manually manage memory**. They need to _explicitly_ tell the computer **when to allocate** memory for _new things_ and **when to free up** memory that is _no longer needed_.

- This can be **powerful, but tricky** as _forgetting to free_ memory can lead to **memory leaks**.

&nbsp;

### Garbage Collection

However, that is not the case in _JavaScript_, for it uses **automatic memory management**.

This means that JavaScript (more specifically **the JavaScript engine** in your _web browser_) **takes care of memory allocation and deallocation** for you. This _automatic process_ is often called **garbage collection**.

_First_, **allocation** happens when you **create** a _variable_, _objects_ or _functions_ in your JavaScript code, **memory is automatically allocated to store them**.

- Then you use this _allocated memory_ when you work with these _variables_, _objects_ or _functions_ in your code.

&nbsp;

The JavaScript engine has clever ways to _figure out_ when something in _memory_ is _no longer needed_.

_Generally_, if there is **no way for your program to access or use a piece of data** anymore, it is considered "_no longer needed_".

- _Periodically_, the **garbage collector runs**, it **finds a memory that is no longer needed** and **frees it up**, making it _available_ for future use.
  - This process _happens automatically_ which is great, for it means that one does not have to worry about managing memory themselves.

&nbsp;

_Nevertheless_, it is still _important to understand_ how _memory management_ works, for you can sometimes \*_accidentally_ **keep references to things you don't need** anymore, **preventing the garbage collector from freeing that memory**.

For example:

```js
function createLargeArray() {
  let largeArray = new Array(1000000);
  return function () {
    console.log(largeArray.length);
  };
}

let printArrayLength = createLargeArray();
printArrayLength();
```

in this code, even after `createLargeArray` finishes running, `largeArray` **cannot be garbage collected**, for the _returned function_ still has _access_ to it. This is a **closure**.

And while closures are _useful_, they can \*_sometimes_ lead to **more memory usage** than one might expect.

&nbsp;

Good coding practices:

- **Avoid global variables** whenever possible.

- **Be mindful of what your functions are closing over**, it can help the JavaScript engine manage _memory_ more _efficiently_.

&nbsp;

## Closures

A closure is **a function that has access to variables in its outer (_enclosing_) lexical scope**, **even after the outer function has returned**.

```js
function outerFunction(x) {
  let y = 10;
  function innerFunction() {
    console.log(x + y);
  }
  return innerFunction;
}

let closure = outerFunction(5);
console.log(closure()); // 15
```

- `outerFunction` takes a parameter `x` and defines a _local variable_ `y`. it then _defines_ an `innerFunction` that uses _both_ `x` and `y`. Finally, it _returns_ `innerFunction`.

- When we call `outerFunction(5)`, it _returns_ `innerFunction` which we _assign_ to the variable `closure`.

- When we later call `closure()`, **it still has access to `x` and `y` from `outerFunction`**, even though `outerFunction` has already _finished executing_.

This is the _essence_ of a closure.

The inner function **maintains a reference** to its _outer lexical environment_, **preserving access to the variables** in that _environment_, even after the outer function has completed.

&nbsp;

Closures are particularly useful for creating **private variables and functions**.

```js
function createCounter() {
  let count = 0;
  return function () {
    count++;
    return count;
  };
}

let counter = createCounter();
console.log(counter()); // 1
console.log(counter()); // 2
```

- `createCounter` _returns_ a _function_ that **increments** and _returns_ a `count` variable.

- The `count` variable is **NOT** _directly accessible from outside_ `createCounter`, but the returned `function` (our "_closure_") has _access_ to it.

- Each time we call `counter()`, it _increments_ and _returns_ the `count`.

&nbsp;

Closures can also **capture multiple variables** from their _outer scope_.

```js
function multiply(x) {
  return function (y) {
    return x * y;
  };
}

let double = multiply(2);
console.log(double(5)); // 10

let triple = multiply(3);
console.log(triple(10)); // 30
```

- The inner function captures the `x` parameter from `multiply`.

- When we create `double` by calling `multiply(2)`, it _returns_ a _function_ that always multiplies its argument by `2`.

&nbsp;

Closures **capture variables by reference**, and **NOT by value**.

- This means **if the value of a captured variable changes**, **the closure will see the new value**.

```js
function createIncrementer() {
  let count = 0;
  return function () {
    count++;
    console.log(count);
  };
}

let increment = createIncrementer();
increment(); // 1
increment(); // 2
```

- Each time we call `increment`, it is working with the _same_ `count` variable, **NOT a copy of its initial value**.

&nbsp;

## Hoisting

Hoisting is JavaScript's default behavior of **moving declarations to the top of their respective scopes** during the _compilation phase_ before the code is executed.

JavaScript runs in two phases:

- **Compilation Phase**: The JavaScript engine goes through your code and **sets up memory space for variables and functions**.
  - This is where _hoisting_ comes into play.

- **Execution Phase**: The JavaScript engine _executes_ the code.

&nbsp;

### Variable Hoisting: `var`

When you declare a variable using the `var` keyword, JavaScript _hoists_ the declaration to the **top of its scope**.

However it's crucial to note that **only the declaration is hoisted**, and **NOT the initialization**.

This means you can _use a variable in your code before you have declared it_, but its value will be `undefined` until you actually _assign a value_ to it.

```js
console.log(x); // undefined
var x = 5;
console.log(x); // 5
```

- in this code even though we use `x` before declaring it, we do NOT get an _error_, instead we get `undefined`. This is because JavaScript _hoists_ the declaration `var x` to the top of its scope but **NOT the initialization** `x = 5`. it is as if the code were rewritten like this:

  ```js
  var x;
  console.log(x); // undefined
  x = 5;
  console.log(x); // 5
  ```

&nbsp;

### Variable Hoisting: `let` & `const`

Hoisting works _differently_ with `let` and `const` declarations introduced in ES6.

```js
console.log(y); // Throws a ReferenceError
let y = 10;
```

- These declarations are _hoisted_ but they are NOT _initialized_, and you can **NOT access them before the actual declaration** in your code.
  - This is often referred to as the **temporal dead zone**.

&nbsp;

### Function Hoisting

When you declare a _function_ using the function declaration syntax, both **the _function_ name and the _function_ body are hoisted**.

This means that you can **call a _function_ before you've declared it** in your code.

```js
sayHello(); // "Hello, World!"

function sayHello() {
  console.log("Hello, World!");
}
```

- In this case, we can call `sayHello()` before its declaration because **the entire _function_ is hoisted to the top of its scope**.

&nbsp;

Understanding _hoisting_ can help you write **cleaner**, **more predictable code**.

However, **relying on hoisting** can make your code **harder to read** and maintain.

Best Practices (Regardless of hoisting):

- **Declare your _variables_ at the top of their scope**

- **Declare your _functions_ before you call them**

This makes your code's behavior _more explicit_ and _easier to understand_ for others and for _your future self_.

&nbsp;

## importing & Exporting Modules

In JavaScript, a _module_ is **a self-contained unit of code** that **encapsulates** related **functions**, **classes**, and **variables**.

Think of a _module_ as **a building block** for your application, much like a _chapter_ in a book.

- Each module focuses on **a specific functionality**, making your code more **organized**, **maintainable**, and **reusable**.

- Modules help **prevent naming conflicts** and allow you to structure your application into **separate**, **interconnected pieces**.

The concept of _modules_ in JavaScript has evolved over time, but the most widely used and supported approach is the **ES6** (_ECMAScript 2015_) module system.

This system provides **a standardized way to define and use modules across different JavaScript environments**.

&nbsp;

### `export`, First

To create a _module_, you write your JavaScript code in a _separate_ file.

Any **variables**, **functions**, or **classes** you want to make available to other parts of your application need to be **explicitly exported** using the `export` keyword.

```js
export function add(a, b) {
  return a + b;
}

export function subtract(a, b) {
  return a - b;
}

const PI = 3.14159;
export { PI };
```

- In this example, we're exporting two functions (`add` and `subtract`) and a constant (`PI`).
  - You can _export_ as many items as you need from a single _module_.

&nbsp;

### Then, `import`

To use the _exported_ modules in another part of your application, you need to _import_ them using the `import` keyword.

```js
import { add, subtract, PI } from "./math.js";

console.log(add(5, 3)); // Outputs: 8
console.log(subtract(10, 4)); // Outputs: 6
console.log(PI); // Outputs: 3.14159
```

- Here, we're _importing_ the specific functions and constant we need from the `math.js` module.
  - The `'./math.js'` part tells JavaScript **where to find the module file** _relative_ to the _current_ file.

&nbsp;

#### Namespace import

Sometimes, you might want to **import everything** a module _exports_. You can do this using the asterisk (`*`) syntax:

```js
import * as Math from "./math.js";

console.log(Math.add(5, 3)); // Outputs: 8
console.log(Math.subtract(10, 4)); // Outputs: 6
console.log(Math.PI); // Outputs: 3.14159
```

- In this case, all _exports_ from `math.js` are **imported as properties of an object** called `Math`.

&nbsp;

### Furthermore, `export default`

Another common pattern is to have **a default export** in a _module_.

This is typically used **when a module primarily exports a single _function_**.

- You can only have **one default export per module**.

```js
// In math.js
export default function multiply(a, b) {
  return a * b;
}

// In app.js
import multiply from "./math.js";

console.log(multiply(4, 5)); // Outputs: 20
```

- When _importing_ a _default export_, there is **NO need to use curly braces** (`{}`), and **you can name the `import` whatever you want**.

&nbsp;

### Browser Compatibility

To use **ES6** modules in the browser, you need to _specify_ the `type` as `module` in your `script` tag:

```html
<script type="module" src="app.js"></script>
```

&nbsp;

in summary, _modules_ provide **a powerful way to organize and structure your JavaScript code**.

They allow you to **break your application into smaller**, **manageable pieces**, **promote code reusability**, and help maintain a clean **separation of concerns**.

&nbsp;

## Callback Functions

in JavaScript, a _callback function_ is **a _function_ that is passed as an _argument_ to another _function_**, so that the _outer function_ can invoke it at a specific point.

imagine you have a _function_, and within the _function_ you want to do something multiple times.

- instead of writing all the code in _one big function_, you can pass a _second function_ (**the callback**) to be executed whenever you need that specific something to be done.

- This allows for more **flexible** and **modular** code.

&nbsp;

### `forEach()`

`forEach` is a _built-in_ method for arrays in JavaScript.

it allows you to **iterate over each element in an array** and **perform an operation on each element**.

- The operation you want to perform is defined in a _callback function_ that you provide to `forEach`.

  ```js
  let numbers = [1, 2, 3, 4, 5];

  numbers.forEach(function (number) {
    console.log(number * 2);
  });

  // OR
  numbers.forEach((number) => console.log(number * 2));
  ```

  - in this example, we have an array of `numbers`.

  - We use the `forEach` method on this array, and we provide a _callback function_ as an _argument_ to `forEach`.

  - This _callback function_ takes _one parameter_, which represents each element in the array.

  - The `forEach` method will call this _callback function_ once for each element in the array.

- The _callback function_ in `forEach` can actually take up to _three arguments_.
  - The **current element** being processed

  - The **index** of the current element

  - The **array** that `forEach` was called upon.

  ```js
  let numbers = [1, 2, 3, 4, 5];

  numbers.forEach((number, index, array) => {
    console.log(`Element ${number} is at index ${index} in array ${array}`);
  });
  ```

  - This would log information about each element, its index, and the original array.

&nbsp;

## Higher-Order Functions

in essence, a _higher order function_ is a _function_ that either **takes one or more _functions_ as arguments**, or **returns a _function_**, or _both_.

The use of _higher order functions_ can lead to more **declarative** and _easier-to-understand_ code.

- instead of describing _step-by-step_ how to accomplish a task (_imperative programming_), _higher order functions_ allow you to describe what you want to accomplish (_declarative programming_).
  - This can make your code more _readable_ and _maintainable_.

&nbsp;

Functions are **first-class citizens** in JavaScript.

- This means that **_functions_ can be treated like any other value**

  They can be:
  - **Assigned to variables**

  - **Passed as arguments** to other _functions_

  - **Returned from _functions_**

This flexibility is what enables the creation and use of _higher order functions_.

&nbsp;

For example, you might have a _function_ that performs a specific operation on each element of an array.

- instead of writing separate _functions_ for different operations, you can create a _higher order function_ that takes the **operation as an argument**.

- This allows you to reuse the **same _function_ structure with different behaviors**.

  ```js
  function operateOnArray(arr, operation) {
    let result = [];

    for (let i = 0; i < arr.length; i++) {
      result.push(operation(arr[i]));
    }

    return result;
  }

  function double(x) {
    return x * 2;
  }

  let numbers = [1, 2, 3, 4, 5];
  let doubledNumbers = operateOnArray(numbers, double);
  console.log(doubledNumbers); // [2, 4, 6, 8, 10]
  ```

  - in this example, `operateOnArray` is a _higher order function_.

  - it takes an _array_ and a _function_ (operation) as _arguments_.

  - it then applies the operation to each element of the array.

  - The `double` function is passed as an _argument_ to `operateOnArray`, demonstrating how _functions_ can be used as _values_.

&nbsp;

### Function Factories

_Higher order functions_ can also **return _functions_**.

This is particularly useful for creating specialized _functions_ based on more general ones. This is often referred to as _function factories_.

```js
function multiplyBy(factor) {
  return function (number) {
    return number * factor;
  };
}

let double = multiplyBy(2);
let triple = multiplyBy(3);

console.log(double(5)); // 10
console.log(triple(5)); // 15
```

- in this case, `multiplyBy` is a _higher order function_ that **returns a new _function_**.
  - This new _function_ is specialized based on the `factor` passed to `multiplyBy`.

- This allows you to create custom multiplication functions with ease.

&nbsp;

`Note`: Many _built-in_ methods for arrays in JavaScript, such as `map()`, `filter()`, and `reduce()`, are _higher order functions_.

&nbsp;

## The Map Method (`.map()`)

The `map` method **creates a new array by applying a given _function_ to each element** of the original array.

- The `map` method **does NOT modify the original array**, but instead **returns a new array**, containing the results of the _function_ applied to each element.

- The `map` method **accepts a callback _function_** where the _function_ is called on every single element in the array.

  ```js
  const numbers = [1, 2, 3, 4, 5];

  const doubled = numbers.map((num) => num * 2);

  console.log(numbers); // [1, 2, 3, 4, 5]
  console.log(doubled); // [2, 4, 6, 8, 10]
  ```

  - The _callback function_ can accept up to _three arguments_.
    - The **current element** being processed

    - The **index** of the current element

    - The **array** that `map` was called upon.

      ```js
      const numbers = [3, 4, 5, 6, 7];

      numbers.map((element, index, array) => {
        console.log(
          `Element ${element} is at index ${index} in array ${array}`,
        );

        return element * 2;
      });
      ```

&nbsp;

## The Filter Method (`.filter()`)

The `filter` method is used to **create a new array with elements that pass a specified test**, making it useful for selectively extracting items based on criteria.

```js
const numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];
const evenNumbers = numbers.filter((num) => num % 2 === 0);

console.log(evenNumbers); // [2, 4, 6, 8, 10]
```

- in this example, we are using the `filter` method, to create a _new array_ of only _even numbers_.

- in this example, the `filter` method **applies a _callback function_ to each element** of the `numbers` array.
  - The _callback_ checks whether each number is _even_ using the remainder operator (`%`).
    - if the number is _even_, the function returns `true`, and that number is _included_ in the _new array_.
      - if it's _odd_, the function returns `false`, and that number is _excluded_.

- if _no elements_ pass the test, the `filter` method returns an empty array`[]`.

  ```js
  const numbers = [2, 4, 6, 8].filter((num) => num > 10);

  console.log(numbers); // []
  ```

&nbsp;

Just like the `map` method, the _callback function_ for the `filter` method accepts the same _three arguments_:

- The _current element_ being processed
- The _index_
- The _array_

&nbsp;

`filter` is incredibly **versatile** and can be used in many scenarios.

You can use it to **remove** `null` _or_ `undefined` values from an array, to **filter objects** based on their _properties_, _or_ to **implement search** functionality.

```js
const developers = [
  { name: "Alice", age: 25 },
  { name: "Bob", age: 30 },
  { name: "Charlie", age: 35 },
  { name: "David", age: 25 },
];

const youngPeople = developers.filter((person) => person.age < 30);
console.log(youngPeople);

// [{ name: "Alice", age: 25 }, { name: "David", age: 25 }]
```

- Returns a new array of objects for individuals younger than 30 years old.

&nbsp;

## The Reduce Method (`.reduce()`)

The `reduce` method allows you to **process an array** and **condense it into a single value**.

- This _single value_ can be a _number_, a _string_, an _object_, or even another _array_.

it is called `reduce` because it reduces an array to a _single output_.

At its core, `reduce` works by **applying a function to each element** in the array, in order, **passing the result of each calculation on to the next**.

- This _function_ is often called the **reducer _function_**.
  - _The reducer function_ takes _two_ main _parameters_:
    - The **accumulator**
      - _The accumulator_ is where you **store** the **running result of the operations**.
        - The **running result of the reduce operation**.

    - The **current value**.
      - _The current value_ is the **array element being processed**.

```js
const numbers = [1, 2, 3, 4, 5];
const sum = numbers.reduce(
  (accumulator, currentValue) => accumulator + currentValue,
  0,
);

console.log(sum); // 15
```

- in this example, we're using `reduce` to get the _sum of all the numbers in the array_.

- _The reducer function_ takes the `accumulator` (which starts at `0`, as specified by the _second argument_ to `reduce`) and _adds each number_ to it.
  - The `reduce` method can also take an **initial value** as its **second argument**.
    - This is the **value** that the `accumulator` **starts with**.

    - in the example above, we set it to `0`.

    - `NOTE`: if you do **NOT** provide an _initial value_, `reduce` will use the **first element** of the array **as the initial** `accumulator`, and **start the process from the second element**.

- The **result** of _each addition_ **becomes the new** `accumulator` for the _next iteration_.

&nbsp;

## Method Chaining

_Method chaining_ is a technique where you **call several methods one after another**.

You can use _method chaining_ on many types of values in JavaScript including _strings_, _arrays_, and _objects_.

- Even though _strings_ are _primitive values_, JavaScript temporarily wraps them in a **String object** when you use a _string method_.

  ```js
  const result = "  Hello, World!  "
    .trim()
    .toLowerCase()
    .replace("world", "JavaScript");

  console.log(result); // "hello, JavaScript!"
  ```

  - in this example, we start with a _string_ and perform _three operations_ in sequence:
    - Trim whitespace

    - Convert to lowercase

    - Replace the string world with JavaScript

  - Each method returns a _new string_, which becomes the target of the _next method call_.

&nbsp;

For instance, consider this example using the `filter`, `map` and `reduce` methods:

```js
const transactions = [
  { amount: 100, type: "credit" },
  { amount: 20, type: "cash" },
  { amount: 150, type: "credit" },
  { amount: 50, type: "cash" },
  { amount: 75, type: "credit" },
];

const totalCreditWithBonus = transactions
  .filter((transaction) => transaction.type === "credit")
  .map((transaction) => transaction.amount * 1.1)
  .reduce((sum, amount) => sum + amount, 0);

console.log(totalCreditWithBonus); // 357.5
```

- in this example, we have an _array_ of `transactions`, where each object has an `amount`, and a _credit card_ or _cash_ `type`.

- We first `filter` through the `transactions` and create a _new array_ of just _credit card_ transactions.
  - Then, we chain the `map` method to the _filtered result_ and for each transaction amount, we multiply it by `1.1` which represents a `10%` bonus.

  - Then, we take that _result_ and chain the `reduce` method to **add up each of the amounts** which results in `357.5`.

&nbsp;

`NOTE`: While method chaining can make code more _concise_ and _readable_, it's important to **use it judiciously**.

Very _long chains_ can become **difficult to debug**, as it's not immediately clear which _step_ in the chain might be causing an issue.

it is often a good practice to **break very _long chains_ into multiple steps** for better _clarity_ and _easier debugging_.

&nbsp;

You can also **chain methods on an object**.

in this case, _each method_ returns `this`, which refers to **the current object**, allowing the next method in the chain to run on it.

```js
const calculator = {
  total: 0,
  add(n) {
    this.total += n;
    return this;
  },
  multiply(n) {
    this.total *= n;
    return this;
  },
  subtract(n) {
    this.total -= n;
    return this;
  },
  getResult() {
    return this.total;
  },
};

const result = calculator.add(5).multiply(2).subtract(3).getResult();
console.log(result); // 7
```

- This way, **each method returns the same object**, so you can keep chaining calls one after another.

&nbsp;

## The Sort Method (`.sort()`)

it is used to **arrange the elements of an array**, and **returns a reference** to the _sorted array_.

- No copy is made, because the **elements are sorted in place**.

```js
array.sort(compareFunction);
```

- The `compareFunction` is an **optional parameter** that _specifies a function_ that **defines the sort order**.

&nbsp;

### Sorting Strings

The _result_ will be a _sorted array_ in an **alphabetical order**.

```js
const fruits = ["Banana", "Orange", "Apple", "Mango"];
fruits.sort();

console.log(fruits); // ["Apple", "Banana", "Mango", "Orange"]
```

&nbsp;

### Sorting Numbers

if you try to use the `sort` method on an _array_ that contains only _numbers_, **without the optional parameter**(`compareFunction`) , you'll get _unexpected results_.(

```js
const numbers = [414, 200, 5, 10, 3];
numbers.sort();

console.log(numbers); // [10, 200, 3, 414, 5]
```

- This is because the `sort` method **converts the elements to strings**, and then **compares their sequences of `UTF-16` code unit values**.
  - `UTF-16` code units are the **numeric values that represent the characters in the string**.
    - Examples of `UTF-16` code units are the numbers `65`, `66`, and `67` which represent the characters `A`, `B`, and `C` _respectively_.

- So, the number `200` appears before the number `3` in the _sorted array_ above, because the string `200` comes before the string `3` when comparing their `UTF-16` code units.

&nbsp;

The _solution_ to this problem is to **provide a compare function** to the `sort` method.

```js
const numbers = [414, 200, 5, 10, 3];

numbers.sort((a, b) => a - b);

console.log(numbers); // [3, 5, 10, 200, 414]
```

- The parameters `a` and `b` are the two elements being compared.
  - The compare function should return a **negative value** if `a` should come _before_ `b`.

  - A **positive value** if `a` should come _after_ `b`.

  - And **zero** if `a` and `b` are _equal_.

- The first comparison is between the numbers `414` and `200`.
  - The result of `414 - 200` is `214`, which is a **positive value**.
    - This means that `414` should come after `200` in the _sorted array_.

- The next comparison is between the numbers `200` and `5`.
  - The result of `200 - 5` is `195`, which is also a **positive value**.
    - This means that `200` should come after `5` in the _sorted array_.

- We repeat this process for all the elements in the array, and the _result_ is a _sorted array of numbers_.

&nbsp;

### `undefined` Values & Empty Slots

When the `sort` method encounters an `undefined` _or_ an **empty slot** value, it does NOT pass that value to the compare function.

instead, `undefined` and **empty slot** values are automatically **moved to the end of the array**.

- The `undefined` values will **come first**, followed by the **empty slots** at the **very end**.

```js
const arr = [, undefined, "banana", "apple"];
arr.sort();

console.log(arr); // ["apple", "banana", undefined, ]
```

&nbsp;

## `every()` & `some()` Methods

Both `every()` and `some()` are very useful when you need to **validate** data or **check for certain conditions** in your arrays.

They can often replace more verbose _loops_ and _conditional statements_, making your code _cleaner_ and more _expressive_.

Both methods **stop executing as soon as they can determine the result**.

- For `every()`, this means it stops **as soon as it finds a** `false` result.

- For `some()`, it stops **as soon as it finds a** `true` result.
  - This can be beneficial for **performance**, especially with **large arrays**.

&nbsp;

### `every()`

This method tests whether all elements in an array pass a test implemented by a _provided function_.

in simpler terms, it **checks if every single item in your array satisfies a condition** you specify.

- The `every()` method returns `true`, **if the _provided function_ returns `true` for all elements** in the array.

- if **any element fails the test**, the method _immediately returns_ `false`, and **stops checking the remaining elements**.

```js
const numbers = [2, 4, 6, 8, 10];
const hasAllEvenNumbers = numbers.every((num) => num % 2 === 0);

console.log(hasAllEvenNumbers); // true
```

`NOTE`: if you use the `every()` method on an **empty array**, it will it return `true`.

&nbsp;

### `some()`

it checks if **at least one element passes the test**.

- Returns `true`, as soon as it finds **an element** that **passes the test**.

- if **no elements pass the test**, it returns `false`.

```js
const numbers = [1, 3, 5, 7, 8, 9];
const hasSomeEvenNumbers = numbers.some((num) => num % 2 === 0);

console.log(hasSomeEvenNumbers); // true
```

`NOTE`: if you use the `some()` method on an **empty array**, it will it return `false`.

&nbsp;

## APIs (Application Programming Interfaces)

APIs establish **a set of rules and protocols** that allow software applications **to communicate with each other** and **exchange data** efficiently.

&nbsp;

### Web APIs

Web APIs are **specifically designed for web applications**, and are essential tools for building modern web applications that can interact with various services and data sources.

There are different types of web APIs for _client-side_ JavaScript development.

- They are NOT part of JavaScript itself.

They are often divided into two main categories:

1. Browser APIs

2. Third-party APIs

&nbsp;

### Browser APIs

Browser APIs **expose data from the browser**. They already come _built-in_ to the browser.

There are various browser APIs that you can use to **handle user interactions**, and to **get more information** from the browser, like the user's current _location_, and more.

They also provide **access to** various **functionalities**, such as:

- Manipulating the structure of the website

- Handling **events**

- Working with **storage**

- Communicating with the **network**

&nbsp;

Some examples of _commonly used Browser APIs_ include:

- The **DOM API**, which you can use to _manipulate HTML elements_, their styles, and attributes.

- The **Storage API**, to _store data_ locally on the users' device.

&nbsp;

### Third-party APIs

They do NOT come _built-in_ to the browser. in order to use them, you need to retrieve their code in some way.

Typically, they come with detailed _documentation_ explaining how to use their services.

- The **Google Maps API**, which you can use to display interactive maps on your website.

- Weather APIs

- Social media APIs

- Payment APIs

- Data APIs

- Translation APIs

And more.

You just need to **find the API that fits your needs**.

&nbsp;

## The DOM (Document Object Model)

DOM is a programming interface that lets us **interact with HTML documents**.

With the DOM, you can **add**, **modify**, or **delete elements** on a webpage.

- You can even make your website _interactive_ by making elements **listen** to, and **respond to events**.

&nbsp;

in the DOM, an HTML document is represented as a **tree of nodes**.

- **Each** element **node** represents **an HTML element** from the HTML document:

  ```html
  <!DOCTYPE html>

  <html lang="en">
    <head>
      <title>DOM Example</title>
    </head>

    <body>
      <h1>What is the DOM?</h1>
      <h2>Let's learn about the DOM</h2>
    </body>
  </html>

  <!-- 
  Document
  ========
  
  HTML
  -----
  
  - Head
    - Title
  - Body
    - H1
    - H2    
  -->
  ```

  - The _HTML document_ is the **root node** in the DOM hierarchy.
    - it has one _child_ node, the `html` element.
      - This is the **root element** of the HTML document, since all other nodes descend from it.

      - The `html` element has two children:
        - The `head` element contains **metadata** about the document.
          - it provides _essential information_ about the webpage.

        - The `body` element contains the **visible content** of the webpage.

&nbsp;

You can access these elements with JavaScript, work with them in your code, and even modify them dynamically.

That's the power of the DOM and Web APIs.

&nbsp;

To access these elements in JavaScript, you can use `getElementById()` and `querySelector()` methods.

These methods are _Web APIs_, because they provide **standardized ways to interact with the DOM** using JavaScript.

&nbsp;

### `getElementById()`

With `getElementById()`, you can get an object that represents the HTML element with the specified `id`.

- Remember that `id`s must be _unique_ in every HTML document, so this method will only return _one Element object_.

  ```js
  const container = document.getElementById("container");
  console.log(container);
  ```

  - You must pass the `id` within quotation marks(`""`) as an argument.

&nbsp;

### `querySelector()`

With `querySelector()`, you can get **the first element** in the HTML document that matches the _CSS selector_ passed as argument.

```js
const sectionEl = document.querySelector("section");
console.log(sectionEl);
```

if you want to select an element by its `class` name using `querySelector()`, you need to _prefix_ the class name with a dot (`.`).

```js
const highlightEl = document.querySelector(".highlight");
console.log(highlightEl);
```

&nbsp;

## `querySelectorAll()`

You can use this method to get a list of _all_ the DOM elements that match a specific CSS selector.

```js
document.querySelectorAll(selectors);
```

- Call it on the `document` object and pass a string(`""`) with the CSS selectors as an argument.
  - The argument must be a **valid CSS selector** string.
    - Otherwise, a `SyntaxError` exception will be thrown.

- `querySelectorAll()` _returns_ a `NodeList` object, a collection of nodes that match the specified CSS selector.
  - The list will contain _one Element_ object for _each element_ that matches the CSS selectors.
    - The elements will be in the order in which they appear in the HTML document.

    - if _no_ matches are found, the list will be _empty_.

Get all the elements of a specific _type_:

```js
document.querySelectorAll("div");
```

All elements with a specific _class_:

```js
document.querySelectorAll(".rounded");
```

<!-- All elements with a specific `id`:

```js
document.querySelectorAll("#logo");
``` -->

All elements with a specific _attribute_, like all links that take users to a specific URL:

```js
document.querySelectorAll("a[href='https://www.freecodecamp.org/']");
```

All `li` items within an `ul` element with the _class_ `ingredients`:

```js
document.querySelectorAll("ul.ingredients li");
```

&nbsp;

Since the method will return a collection of nodes(`NodeList`), you can assign this collection to a _variable_ and use it in your programs to work with the individual elements.

```js
const matches = document.querySelectorAll(selectors);
```

For example, if you have this `ul` with three `li` items:

```js
<ul class="ingredients">
  <li>Flour</li>
  <li>Cheese</li>
  <li>Water</li>
</ul>
```

You can call the `querySelectorAll()` method to match all `li` items within the `ul` with the class `ingredients` and assign the _return_ value to the `matches` constant:

```js
const matches = document.querySelectorAll("ul.ingredients li");
```

This will _return_ a collection of `3` nodes. _Each node_ represents an `li` element:

```js
// NodeList(3)
{
  0: `<li>Flour</li>`,
  1: `<li>Cheese</li>`,
  2: `<li>Water</li>`,
  length: 3,
}
```

&nbsp;

### `NodeList`

A `NodeList` is an _**array-like**_ collection: you can access its items by _index_ and iterate over it, but it is **NOT an array** and does NOT have every array method.

- For example, `map()` is not available directly on a `NodeList`.
  - You can use `Array.from(matches)` or `[...matches]` to _create an array_ when you need array methods.

You can access the _individual elements_ of the collection with their _corresponding indices_.

```js
console.log(matches[0]);
console.log(matches[1]);
console.log(matches[2]);
```

The output:

```html
<li>Flour</li>
<li>Cheese</li>
<li>Water</li>
```

&nbsp;

## `getElementsByClassName()`

&nbsp;

## DOM Nodes

Just as a real tree has large and small branches connected in **a hierarchical structure**, DOM nodes also have _direct_ and _indirect_ relationships with one another.

- A **parent node** is an element that _contains other elements_.

- A **child node** is an element that is _contained within another element_.

- **Sibling nodes** are elements that _share the same parent_.

- **Descendant nodes** are elements that are _contained within another element_, either _directly_ or _indirectly_.
  - An element is considered a _descendant_ of another one, if it can be reached by going through the DOM tree downwards from its ancestor.

- An **ancestor node** is an element that is **higher up in the DOM tree hierarchy** than another element.

&nbsp;

```html
<!DOCTYPE html>
<html>
  <head>
    <title>DOM Tree Example</title>
  </head>
  <body>
    <h1>Heading 1</h1>
    <p>Paragraph 1</p>
    <ul>
      <li>List item 1</li>
      <li>List item 2</li>
    </ul>
  </body>
</html>
```

- The root of the DOM tree is the `html` element.
  - it's the _top-level_ container for all the content of an HTML document.

  - All other nodes are _descendants_ of this root node.

- The `body` element is the _parent_ of the `p` element, while the `p` element is a _child_ of the `body` element.

- The two `li` elements share the same `ul` parent, so they are _siblings_.
  - Similarly, the `h1` and `p` elements are _siblings_ because they share the same _parent_, the `body` element.

- The list item `li` elements are _descendants_ of the `body` element, since they are _indirectly_ contained within it.
  - The `body` element is an _ancestor_ of the list item `li` elements.

&nbsp;

## `innerHTML`

`innerHTML` is a property of `Element` objects that you can use to set their HTML markup.

it is used to **dynamically inject HTML content** into an element.

With `innerHTML`, you can **set the HTML structure of an existing element with a string**, creating all the necessary nodes.

This is an _example_. We have an empty `div` and we'll add some elements within it using the `innerHTML` property:

```html
<div id="container">
  <!-- Add new elements here -->
</div>
```

First, we need to **select the element** by its `id`:

```js
const container = document.getElementById("container");
```

Then, we set the `innerHTML` property of the container to a **string**.

- This string has to have **all the markup necessary to represent the nodes**, and the structure that you want to create.
  - You can think of it as writing HTML within a string.

```js
const container = document.getElementById("container");
container.innerHTML = "<ul><li>Cheese</li><li>Tomato</li></ul>";
```

- We will set the innerHTML of this element to an `ul` of pizza ingredients (cheese and tomato).
  - You can also write the string on **multiple lines** if it makes the markup easier to understand.
    - The important thing is that the markup accurately represents the HTML structure you want to create.

After running this code, you will see the following HTML structure if you inspect your markup.

```html
<div id="container">
  <ul>
    <li>Cheese</li>
    <li>Tomato</li>
  </ul>
</div>
```

- The new nodes were created and added dynamically to the DOM after the string was parsed.

&nbsp;

### Security Risk! (insertion of malicious content.)

`innerHTML` can be very helpful for certain scenarios. However, it does have some security risks that you should be familiar with.

- DO NOT use it if you don't have full control over the string.

For example, if the string will be entered by the user, you shouldn't use `innerHTML` because the user might insert malicious content into your website.

Because of this, it's usually _recommended_ to use `textContent` instead, to insert plain text.

&nbsp;

## `innerText`

`innerText` represents the **visible text** content of the HTML element and its descendants.

- This property DOES NOT include _hidden_ text or HTML tags, only rendered text.

&nbsp;

For example, here you can see a `div` element that contains two paragraphs:

```html
<div id="container">
  <p>Hello, World!</p>
  <p>I'm learning JavaScript</p>
  <p hidden>I'm burnt out m'lord.(</p>
</div>
```

If we get a reference to this HTML element in our JavaScript code using `getElementById()`, we can access the `innerText` property of this element:

```js
const container = document.getElementById("container");
console.log(container.innerText);
```

This is the inner text of this element:

```text
Hello, World!
I'm learning JavaScript
```

- The property _returns_ a string with the text contained within the element, including text from its _descendants_.

- `innerText` only returns the text that is **visible at the particular moment** when the string is requested.
  - if a child element is _hidden_, its text WOULD NOT be visible.

&nbsp;

You can **set** the `innerText` of an HTML element like this:

```js
const container = document.getElementById("container");
container.innerText = "JavaScript is awesome!";
```

- This will **replace the existing text** and add a line break element (`br`) element for every line break.

&nbsp;

`NOTE:` Since `innerText` takes visibility into account, getting its value triggers a process called "**reflow**", that **recalculates the position of certain elements** on the website. This process can be **computationally intensive**, so you should **avoid** triggering it if possible.

&nbsp;

## `textContent` (Recommended)

`textContent` returns the plain text content of an element, including **all the text** within its descendants; **visible and hidden**.

The most important difference between `innerText` and `textContent` is that `textContent` always _returns_ the **full text content** of an HTML element and its descendants, regardless of whether it's visible or hidden.

&nbsp;

```html
<div id="container">
  <p>Hello, World!</p>
  <p hidden>I'm learning JavaScript</p>
</div>
```

if an HTML element is NOT visible, like you can see over here, where we’ve hidden the second paragraph, its text will still be included in this property:

```js
const container = document.getElementById("container");
console.log(container.textContent);
```

The output:

```text
Hello, World!
I'm learning JavaScript
```

`textContent` will also include the content of elements like `script` and `style`.

&nbsp;

it is recommended to use the `textContent` property to insert plain text, instead of using `innerHTML`.

```js
const container = document.getElementById("container");
container.textContent = "New content";
```

- if you try to **replace** the value of `textContent` on a node, it will **remove all its child nodes** and _replace_ them with a **single text node** containing the _new string_:

&nbsp;

## `createElement()`

Another way to create a new node is by using the `createElement()` method.

With this new method, you can **create a new element by specifying its tag name**.

For example, if you want to create an image element, you would pass the `img` tag as a string when calling this method:

```js
document.createElement("img");
```

And you can assign this new object to a variable:

```js
const img = document.createElement("img");
```

- The `createElement()` method _returns_ a new `HTMLElement` object if the document is an `HTMLDocument`. Else, it returns an `Element` object.

&nbsp;

Once you have this new element ready, you can add it to the DOM as a child of another existing element using the `appendChild()` method, or you can insert it at a specific location using other methods.

- Choose the one that best fits your needs.

```js
const container = document.getElementById("container");
const img = document.createElement("img");
img.src = "https://cdn.freecodecamp.org/curriculum/cat-photo-app/lasagna.jpg";
img.alt = "A slice of lasagna on a plate.";
container.appendChild(img);
```

&nbsp;

## `appendChild()`

The `appendChild()` method is used to **add a node to the end** of the list of _children_ of a specified _parent_ node.

```js
parentNode.appendChild(newNode);
```

Here's an example:

```html
<ul id="desserts">
  <li>Cake</li>
  <li>Pie</li>
</ul>
```

```js
// To access that list inside the JavaScript file, we can use the getElementById() method:
const dessertsList = document.getElementById("desserts");

// Then we need to create a new list item element using the createElement() method:
const listItem = document.createElement("li");

// To add text content to the new list item element, you can use the textContent property:
listItem.textContent = "Cookies";

// To add that node to the end of the list of children of the ul element, we can use the appendChild() method:
dessertsList.appendChild(listItem);
```

- Now the list will show Cake, Pie, and Cookies.

&nbsp;

## `removeChild()`

To **remove a node** from the DOM, you can use the `removeChild()` method.

```js
parentNode.removeChild(childNode);
```

Here's an example:

```html
<section id="example-section">
  <h2>Example sub heading</h2>
  <p>first paragraph</p>
  <p>second paragraph</p>
</section>
```

```js
// We can access the section element inside of the JavaScript file using the getElementById() method:
const sectionEl = document.getElementById("example-section");

// Once we have the reference to the section element, we can then access that last paragraph using the querySelector() method:
const lastParagraph = document.querySelector("#example-section p:last-of-type");

// Now that we have the parent and child nodes, we can remove the last paragraph element from the section element using the removeChild() method:
sectionEl.removeChild(lastParagraph);
```

- Now there only will be the first paragraph `p` element.

&nbsp;

##

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;
