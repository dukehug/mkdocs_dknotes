
# Go Multiple Variable Declaration

2026-12-23 20:25

Tags: #golang 

Author:  Duke Hsu

---

## Topic

1. Go Multiple Variable Declaration
2. Go  Variable Declaration in a Block

## 1. Multiple Variable Declaration

Declare multiple variables on the same line

Example:

```go
package main
import "fmt"

func main(){
	var a, b, c, d int = 1, 3, 5, 7
	
	fmt.Println(a)
	fmt.Println(b)
	fmt.Println(c)
	fmt.Println(d)
}
```



!!!note Note
	 If you use the `type` keyword, it is only possible to declare **one type** of variable per line.
	 If the `type` keyword is not specified, you can declare different types of variables on the same line:

Example:

```go
package main
import "fmt"

func main(){
	var a, b = 6, "Hello"
	c, d := 7, "Duke!"
	
	fmt.Println(a)
	fmt.Println(b)
	fmt.Println(c)
	fmt.Println(d)
}
```



## 2. Go  Variable Declaration in a Block

Multiple variable declarations can also be grouped together into a block for greater readability:

Example:

```go
package main
import "fmt"

func main(){
	var(
		a int
		b int = 1
		c string = "Duke"
	)
	
	fmt.Println(a)
	fmt.Println(b)
	fmt.Println(c)
}
```




----
## References
