Welcome to the GO-NOTES wiki!

### Go
Function, Fields, Struct start in Capital letters are Public and Small letters are Private
```go
type MyPublicStruct struct { //Accessible to other package (Public)
    ExportedField string // Accessible to other package (Public)
    privateField  int    // Accessible within package (Private)
}
type myPrivateStruct struct { // Accessible within package (Private)
    Data string // Accessible to other package (Public)
}
func testOnly(){} //Accessible within package (Private)
func Test(){} //Accessible to other package (Public)
```

### Go Module and Package
Go file that use "package main" in a Go Module can share code
```go
//hello.go
package main
func main(){
   Test() //Test func called here
}
//test.go
package main
func Test(){}
```

### Go Workspace

### Data Types

### Arrays

### Variable
Short Variable Declaration
```go
func main() { 
   //var name string
   //name = FullName("john", "doe") 
   
   //This is same to "short variable declaration" :=
   name := FullName("john", "doe")  
   fmt.Println(name)
}
func FullName(fname string, lname string) (name string) {
   name = fname + lname
   return name
}
```
### Functions
Function start with Capital letter are public (access in other package) while Small letter are private (within package).
```go
//module/package_one/package1.go
package package1
func Test(){}
//module/package_two/package2.go
package package2
import(
   "module/package_one"
)
func testAgain(){}
func main(){
   package1.Test()
   testAgain()
}
```
Multiple return
```go
func Test(name string)(string, int) {
   return "john", 45 //return string and int
}
```
Naked and Named return
```go
func FullName(fname string, lname string) (name string) {
   name = fname + lname
   return    //This is Naked return
   //We can also do "return name"
}
func main() { 
   FullName("john", "doe") 
}
```
### Channels (For Asynchronous)

### Struct

### Go File

### Resources

[Go By Example](https://gobyexample.com/)

[Go Tutorial](https://go.dev/doc/tutorial/)