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
Go function names are sensitive it should start to Capital Letter
```
func Test(){}
```
Go Multiple return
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