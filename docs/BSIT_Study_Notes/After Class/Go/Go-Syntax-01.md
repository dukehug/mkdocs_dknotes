
# Go Syntax 01

2026-12-22 21:18

Tags: #golang 

Author:  Duke Hsu

---

## Topic

1. Go file  layout
2. Example


## 1. Go file layout

```go
package main  //Package declaration
import "fmt"  //Import package

//functions
func main(){
	fmt.Println("Hello, Go")
	//statements and expressions
}
```


## 2. Example 

write this code and save as  `hello.go`

```go
package main 
import "fmt"

func main(){
	fmt.Println("Hello, Duke")
}
```

### 2.1  Run the code

`go run ./hello.go `

output: 

Hello, Duke


### 2.2. Save the program as an executable 

`go build ./hello.go`

execute  `hello.exe`

`./hello.exe`

output:

Hello, Duke







----
## References
