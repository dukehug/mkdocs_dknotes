
# Go Variables  

2026-12-22 21:46

Tags: #golang 

Author:  Duke Hsu

---

## Topic

1. Go Variable Types
2. Creating Variables
3. Variable Declaration With Initial Value 
4. Variable Declaration Without Initial Value 
5. Value Assignment After Declaration
6. Difference Between var and `:=`


## 1. Go Variable Types 

-  `int` - stores integers (whole numbers). such as 123 or -123
- `float32`  - stores floating point numbers, with decimals, such as 19.99  or -19.99
- `string` - stores text, such as "Hello World". String values are surrounded by double quotes.
- `bool` - stores values with two states: true or false

[Data types: ](https://www.w3schools.com/go/go_data_types.php)

Basic Data Types 
- bool
- Numeric
- string

Boolean
Integer
Float
String

## 2. Creating Variables

### 2.1 with the `var` keyword

Syntax

`var variablename type = vale`

Example

```go
var stundent1 string = "John" //type is string
```

### 2.2  with the `:=` keyword

Syntax

`variablename := value`

Example:

```go
var name = "duke" //type is inferred
age := 18 //type is inferred
```


## 3. Variable Declaration With Initial Value 

if the value of a variable is know from the start, you can declare the variable and assign a value to it on one line

Example:

```go
package main
import "fmt"

func main(){
	var student1 string = "John"
	var student2 = "duke"
	age := 19 
	
	fmt.Println(student1)
	fmt.Println(student2)
	fmt.Println(age)
}
```

## 4. Variable Declaration Without Initial Value 

In Go, all variables are initialized. So, if you declare a variable without an initial value, its value will be set to the default value of its type

Example:

```go
package main
import "fmt"

func main(){
	var a string
	var b int
	var c bool
	
	fmt.Println(a)
	fmt.Println(b)
	fmt.Println(c)
}
```

output:

```go
      //empty
0
false
```

## 5. Value Assignment After Declaration

It is possible to assign a value to a variable after it is declared. This is helpful for cases the value is not initially known.

```go
package main
import "fmt"

func main(){
	var student string
	student = "Duke"
	fmt.Println(student)
}
```


output:

`Duke`

## 6.  Difference Between `var` and  `:=`

|var|:=|
|---|---|
|Can be used **inside** and **outside** of functions|Can only be used **inside** functions|
|Variable declaration and value assignment **can be done separately**|Variable declaration and value assignment **cannot be done separately** (must be done in the same line)|



----
## References


https://www.w3schools.com/go/go_variables.php