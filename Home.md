Welcome to the GO-NOTES wiki!

### Go File Architecture
Go file that use "package main" in a Go Module can share code
```
//hello.go
package main
func main(){
   Test() //Test func called here
}
//test.go
package main
func Test(){}
```

### 

### Variables

### Data Types

### Arrays

### Functions
Function start with Capital letter are public (access in other package) while Small letter are private (within package).
```
func Test(){}
```
multiple return
```
func Test(name string)(string, int) {
   return "john", 45
}
```

### Channels (For Asynchronous)

### Struct

### Go File

### Resources

[Go By Example](https://gobyexample.com/)

[Go Tutorial](https://go.dev/doc/tutorial/)