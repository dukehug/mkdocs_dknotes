
# Go Constants 06

2026-12-23 20:40

Tags: #golang 

Author:  Duke Hsu

---

## Topic 

1. `const` keyword  and Declaring a Constant
2. Constant Rules  
3. Constant Types
4. Multiple Constants Declaration 

##  1.`const` Keyword

- The `const` keyword declares the variable as "constant", which  means that it is unchangeable and read-only 

Syntax 

```go
const CONSTNAME type = value
```


!!!note Note 
	 The value of a constant must be assigned when you declare it .

Example:

```go
package main 
import "fmt"

const PI = 3.14

func main(){
	fmt.Println(PI)
}
```

## 2. Constant Rules 

- Constant names follow the same naming rules as variables. 
- Constant names are usually written in uppercase letters ( for easy identification and differentiation from variables)
- Constants can be declared both inside and outside of a function . 

## 3. Constant Types

### 3.1 Typed constants 

Typed constants are declared with a defined type

Example:

```go
package main
import "fmt"

const A int = 158 //typed constants

func main(){
	fmt.Println(A)
}
```


### 3.2 Untyped Constants

Untyped constants are declared without a type.

Example:

```go
package main
import "fmt"

const A = 158 //untyped constants

func main(){
	fmt.Println(A)
}
```


!!!warning Warning
	 When a constant is declared , it is not possible to change the value later. 

## 4. Multiple Constants Declaration 

Multiple constants can be grouped together into a block for readability 

Example

```go
package main
import "fmt"

const (
	AGE = 22
	NAME = "Duke"
	POSITION = "IT"
)

func main(){
	fmt.Println(AGE)
	fmt.Println(NAME)
	fmt.Println(POSITION)
}
```



----
## References

https://www.w3schools.com/go/go_constants.php