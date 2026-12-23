
# Go  Naming  Rules 

2026-12-23 20:33

Tags: #golang 

Author:  Duke Hsu

---

## Topic 

1. Variable Naming Rules
2. Rule Types and Example 

## 1. Go variable naming rules

- A variable name must start with a letter or an underscore character `(_)`
- A variable name cannot start with a digit
- A variable name can only contain alpha-numeric characters and underscores `(a-z, A-Z,0-9, and _)`
- Variable names are case-sensitive
- There is no limit on the length of the variable name
- A variable name cannot contain spaces
- The variable name cannot be any Go keywords 

## 2. Rule Types and Example 

### 2.1. Camel Case 

Each word, except the first, stats with a capital letter:

```go
myVariableName = "Duke"
```


### 2.2 Pascal Case

Each word starts with a capital letter:

```go
MyVariableName = "Duke"
```


### 2.3 Snake Case

Each word is separated by an underscore character:

```go
my_variable_name = "Duke"
```





----
## References
