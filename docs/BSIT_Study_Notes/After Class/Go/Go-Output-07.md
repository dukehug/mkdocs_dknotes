
# Go  Output 

2026-12-24 21:33

Tags: #golang 

Author:  Duke Hsu

---

## Topic

1. `Print()` Function
2. `Println()` Function
3. `Printf()` Function 

## 1.  The `Print()` Function 

`Print()` function prints its arguments with their default format. 

Example

```go
package main
import "fmt"

func main(){
	var i, j string = "Hello", "Duke"
	
	fmt.Print(i)
	fmt.Print(j)
}
```

Output:

```
HelloDuke
```

if u want to  print the arguments in new lines, u need to use `\n`

!!!tip Tips
	 `\n` creates new lines

Example:

```go
package main
improt "fmt"

func main(){
	var i, j string = "Hello", "Duke"
	
	fmt.Print(i,"\n")
	fmt.Print(j,"\n") //if u want to add space use " "
}
```


Output:
```
Hello
Duke
```

## 2. The `Println()` Function

The `Println()` function is similar to `Print()` with the difference that a whitespace is added between the arguments, and a new line is added at the end. 

Example:

```go
package main
import "fmt"

func main(){
	var i, j string = "Hello", "Duke"
	fmt.Println(i,j)
}
```

Output:

```
Hello Duke
```


## 3. The `Printf()` Function 

The `Printf()` function first formats its argument based on the given formatting verb and then prints them. 

- `%v` is used to print the value of the arguments.
- `%T` is used to print the type of the arguments. 

Example:

```go
package main
import "fmt"

func main(){
	var name string = "Duke"
	var age int = 18
	
	fmt.Printf("name has value: %v and Type: %T\n", name, name) //use %v and %T
	fmt.Printf("age has value: %v and Type: %T\n", age, age)
	
}
```

Output:

```
name has value: Duke and Type: string
age has value: 18 and Type: int
```




----
## References


https://www.w3schools.com/go/go_output.php