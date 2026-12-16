<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=30&pause=1000&color=58A6FF&center=true&vCenter=true&width=650&lines=HTEN+(Hyper+Ten);An+Experimental+Independent+Language;Own+Syntax.+Own+Runtime.+Own+Ecosystem." alt="HTEN animated introduction" />

**An experimental independent programming language**

[![Language](https://img.shields.io/badge/Language-HTEN-58A6FF?style=for-the-badge)](#)
[![Status](https://img.shields.io/badge/Status-Experimental-orange?style=for-the-badge)](#)
[![Inspired by](https://img.shields.io/badge/Inspired%20by-Python-3776AB?style=for-the-badge)](#)

*Python-inspired readability. A distinct syntax identity.*

</div>

---

## Introduction

Hi, I'm **Anandhu**, a developer from Kerala, India. I'm building **HTEN (Hyper Ten)**, an experimental independent programming language.

HTEN takes inspiration from Python's readability and simplicity, while exploring its own syntax elements, operators, and language conventions. The project is in active development, with work focused on the language syntax and interpreter.

This repository documents the current HTEN syntax design. Some elements may still be experimental or under implementation, so the reference describes the language's current design rather than promising that every feature is already complete.

## At a glance

- **Name:** Hyper Ten
- **Short name:** HTEN
- **File extension:** `.h10`
- **Language direction:** Independent, general-purpose programming language
- **Syntax inspiration:** Python
- **Current focus:** Syntax design and interpreter development

## Basic syntax reference

### 1. Basic input and output

| Syntax | Use | Example |
|---|---|---|
| `ten.p" "` | Display output | `ten.p"Hello"` |
| `ten.i""` | Get user input | `ten.i"enter name"` |
| `ten.type""` | Identify data type | `ten.type"10"` |
| `ten. {}len/` | Find length | `ten.{}len/="Hello"` |
| `ten.id,` | Get object identity | `ten.id, "x"` |
| `ten.*help` | Show documentation | `ten.*help="print"` |
| `ten.*dir` | List attributes | `ten.*dir="str"` |

```hten
ten.p"Hello World"

ten.name{strg} = ten.i"Enter your name: "

ten.p="Welcome",(name)
```

### 2. Variables and data types

| Syntax / type | Use | Example |
|---|---|---|
| `int` | Whole numbers | `age{int}= 18` |
| `float` | Decimal numbers | `height{float} = 1.75` |
| `strg` | Text | `name = {strg}"Anandhu"` |
| `booln` | True or False | `active{booln} = True` |
| `complex-num` | Complex numbers | `x{complex-num} = 2 + 3j` |
| `ten.list{}` | Changeable collection | `ten.list{ ten.p[1,2,3,4] }` |
| `ten.tuple{}` | Unchangeable collection | `ten.tuple{ ten.p[1,2,3,4] }` |
| `ten.dict{}` | Key-value data; data type is not separately mentioned | `ten.dist{ ten.p[("name":"Hten" "time":"12")] }` |
| `ten.set{}` | Unique values that are immutable and unordered | `ten.set{ ten.p[1,2,3,4] }` |
| `ten.non{/}` | No assigned value | `ten.non{/}="x"` |

### 3. Mathematical operators

| Operator | Use | Example | Result |
|---|---|---:|---:|
| `+` | Addition | `10 + 5` | `15` |
| `-` | Subtraction | `10 - 5` | `5` |
| `*` | Multiplication | `10 * 5` | `50` |
| `/` | Division | `10 / 5` | `2.0` |
| `//` | Floor division | `11 // 5` | `2` |
| `%` | Remainder | `11 % 5` | `1` |
| `**` | Power | `2 ** 3` | `8` |

HTEN arithmetic output uses the colon processing form and `ten.*/` to print the processed result:

```hten
ten.num1{int}="10"
ten.num2{int}="20"
ten.p:{num1+num2}=ten.*/ 
```

### 4. Comparison elements

| Operator | Use |
|---|---|
| `==` | Check equality |
| `!=` | Check inequality |
| `>` | Greater than |
| `<` | Less than |
| `>=` | Greater than or equal |
| `<=` | Less than or equal |

```hten
ten.age{int}= 18

ten.p{}"(age == 18)"
ten.p{}"(age > 15)"
ten.p{}"(age < 20)"
```

### 5. Logical elements

| Element | Use |
|---|---|
| `&&` | Both conditions must be true |
| `or` | At least one condition must be true |
| `not` | Reverses a Boolean result |

```hten
ten.age{int} = 20

if:{(age) >= 18 and (age) <= 60}
    ten.p"Eligible"
```

### 6. Conditional elements

| Element | Use |
|---|---|
| `if` | Check a condition |
| `elif` | Check another condition |
| `else` | Execute alternative code |

```hten
ten.marks{int} = "85"

if{marks >= 90};
    ten.p"A+"
elif {marks >= 80};
    ten.p"A"
else:{}
    ten.p"Below A"
```

### 7. Loop elements

| Element | Use |
|---|---|
| `for` | Repeat over a sequence |
| `while` | Repeat while a condition is true |
| `break` | Stop a loop |
| `continue` | Skip current iteration |
| `pass` | Empty placeholder |
| `range("")` | Generate a number sequence |
| `ten.lop{}` | Start a loop |

```hten
ten.lop{
for i in range("5");
    ten.p"i"
}
```

```hten
ten.lop{

    "i"= 0
while ("i") < 5;
    ten.p"i"
    "i"+= 1
}
```

### 8. Function elements

| Element | Use |
|---|---|
| `def{}` | Create a function |
| `/return` | Send a result back |
| `tcom` | Create an anonymous function |
| `yield` | Produce generator values |
| `*args` | Accept multiple positional arguments |
| `*kwargs` | Accept multiple keyword arguments |

```hten
def{add"(a),(b)";

    /return "(a)+(b)"

result = add"(10),(20)":
}
ten.p"(result)"
```

### 9. String elements

| Element | Use |
|---|---|
| `.t/upper{}` | Convert to uppercase |
| `.t/lower{}` | Convert to lowercase |
| `.t/capitalize{}` | Capitalize first letter |
| `.t/title{}` | Convert to title case |
| `.t/strip{}` | Remove surrounding spaces |
| `.t/replace{}` | Replace text |
| `.t/split{}` | Split text |
| `.t/join{}` | Join text |
| `.t/find{}` | Find text |
| `.t/count{}` | Count occurrences |
| `.t/startswith{}` | Check starting text |
| `.t/endswith{}` | Check ending text |
| `.t/isdigit{}` | Check digits |
| `.t/isalpha{}` | Check letters |

```hten
ten.name{strg} = "anandhu"

ten.p(name.t/upper{}
ten.p(name.t/capitalize{}
ten.p(name.t/replace{"(a), (A)"}
```

### 10. List elements

| Element | Use |
|---|---|
| `.t/append{}` | Add an item |
| `.t/extend{}` | Add multiple items |
| `.t/insert{}` | Insert at a position |
| `.t/remove{}` | Remove an item |
| `.t/pop{}` | Remove and return an item |
| `.t/clear{}` | Remove all items |
| `.t/sort{}` | Sort items |
| `.t/reverse{}` | Reverse items |
| `.t/index{}` | Find item position |
| `.t/count{}` | Count occurrences |
| `.* copy{}` | Copy list |

```hten
ten.list{
    ten.numbers[1,2,3,4,20]

    (numbers).t/append{"(40)"}
    (numbers).t/remove{"(20)"}
}
ten.p"(numbers)"
```

### 11. Dictionary elements

| Element | Use |
|---|---|
| `.*keys{}` | Get all keys |
| `.*values{}` | Get all values |
| `.*items{}` | Get key-value pairs |
| `.*get{}` | Retrieve a value |
| `.*update{}` | Update dictionary |
| `.*pop{}` | Remove a key |
| `.*clear{}` | Clear dictionary |
| `.*copy{}` | Copy dictionary |
| `.*setdefault{}` | Get or create a key |

```hten
ten.dist{
    ten.user[("name":"Hten"
        "time":"12")]
}
ten.p"user.get"(name)""
ten.p"user.keys{}"
ten.p"user.values{}"
```

### 12. Type conversion elements

| Element | Use |
|---|---|
| `t/int{}` | Convert to integer |
| `t/float{}` | Convert to decimal |
| `t/str{}` | Convert to text |
| `t/bool{}` | Convert to Boolean |
| `t/list{}` | Convert to list |
| `tuple{}` | Convert to tuple |
| `set{}` | Convert to set |
| `dict{}` | Create dictionary |
| `complex-num{}` | Create complex number |
| `bytes{}` | Create bytes |
| `bin{}` | Convert to binary |
| `hex{}` | Convert to hexadecimal |
| `oct{}` | Convert to octal |

```hten
ten.number{int} = "100"

ten.converted = int{"(number)"}

ten.p"(converted + 50)"
```

### 13. Import elements

| Element | Use |
|---|---|
| `imp/lib` | Import a module |
| `from` | Import specific elements |
| `as` | Give an alias |

```hten
imp/lib

ten.p"(math.sqrt"(25)")"
```

```hten
from random imp/lib randint

ten.p"(randint"(1, 100)")"
```

### 14. Exception handling elements

| Element | Use |
|---|---|
| `ten.try{}` | Test code for errors |
| `ten.except{}` | Handle errors |
| `else` | Run if no exception occurs |
| `ten.finally{}` | Run cleanup code |
| `ten.raise{}` | Generate an exception |
| `ten.assert{}` | Test an assumption |

```hten
ten.try{
    ten.number{int}= ten.i"Enter number: "
    ten.p"(number)"
}
ten.except{ValueError}
    ten.p"Invalid input"

ten.finally{};
    ten.p"Finished"
```

### 15. File handling elements

| Element | Use |
|---|---|
| `t/open{}` | Open a file |
| `.t/read{}` | Read file content |
| `.t/readline{}` | Read one line |
| `.t/readlines{}` | Read all lines |
| `.t/write{}` | Write content |
| `.t/writelines{}` | Write multiple lines |
| `.t/close{}` | Close file |
| `.t/seek{}` | Change file position |
| `.t/tell{}` | Get file position |
| `ten.with` | Manage file resources |

```hten
with t/open("data.txt", "w") as file;
    file.t/write{"(Hello Python)"}
```

### 16. Object-oriented programming elements

| Element | Use |
|---|---|
| `ten.class` | Create a class |
| `self` | Refer to current object |
| `t/init{}` | Initialize an object |
| `super{}` | Access parent class |
| `@staticmethod` | Define static method |
| `@classmethod` | Define class method |
| `@property` | Create managed property |
| `/isinstance{}` | Check object type |
| `/issubclass{}` | Check class inheritance |

### 17. Advanced programming elements

| Element | Use |
|---|---|
| `t/async` | Define asynchronous function |
| `await` | Await asynchronous operation |
| `ten.global` | Access global variable |
| `ten.nonlocal` | Access enclosing variable |
| `tdel` | Delete reference |
| `is` | Check object identity |
| `in` | Check membership |
| `map{}` | Transform values |
| `enumerate{}` | Get index and value |
| `zip{}` | Combine sequences |
| `filter{}` | Filter values |
| `/sorted{}` | Sort values |
| `reversed{}` | Reverse iteration |
| `/iter{}` | Create iterator |
| `/next{}` | Get next iterator value |

## HTEN symbol and syntax rules

| Symbol | Current meaning |
|---|---|
| `:` | Used to define arithmetic processing; also acts as the Current Block/Group Stop Operator. |
| `;` | Used when a block of code runs after it. |
| `()` | Used for specifying variables. |
| `{}` | Used for processing tasks such as operations. |
| `""` | Used for printing or specifying code. |
| `ten.*/` | Prints the processed answer inside print. |

### Multiple types in one variable

A variable can contain more than one type:

```hten
ten.a{int, strg}="Anandhu, 20"
```

Output: `Anandhu,20`

The string value must display in the front row. Separating the values:

```hten
ten.a{int, strg}="Anandhu,(+)20"
```

Output: `Anandhu20`

### Colon — Current Block/Group Stop Operator

- Stops execution of the current code block or group.
- It does not automatically stop the entire program.
- Its scope is the current block or group.

---

## Project status

HTEN is an experimental project under development. Syntax and implementation may evolve as the interpreter and language architecture progress. Contributions, constructive criticism, and technical discussion are welcome.

## Feedback

If you have experience with programming-language design, interpreters, parsers, or language runtimes, I'd appreciate your thoughts on the syntax and design.

**Developer:** Anandhu  
**Project:** HTEN — Hyper Ten

---

<div align="center">

**HTEN — Own Syntax. Own Runtime. Own Ecosystem.**

*Built with curiosity in Kerala, India.*

</div>
