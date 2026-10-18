## defer
 `defer` schedules a function call to run **later, when the surrounding function is about to return**.
 timeline of defer 
```
	 Enter function
	    ↓
	Run normal code
	    ↓
	Function is about to return
	    ↓
	Run deferred calls
	    ↓
	Return
```

If you defer multiple functions, they execute in **(LIFO) last-in, first-out** order.

notice
- **Arguments are evaluated immediately**
	```go
	func main() {
		x := 10
	
		defer fmt.Println(x)
	
		x = 20
	}
	```
	output
		`10
	```go
	func main() {
		x := 10
	
		defer func(value int) {
			fmt.Println(value)
		}(x)
	
		x = 20
	}
	```
	output:
		`10`
	```go
	func main() {
		x := 10
	
		defer func() {
			fmt.Println(x)
		}()
	
		x = 20
	}
	```
	output:
		`20`
- **defer and panic**
	```go
	func main() {
		defer fmt.Println("cleanup")
	
		panic("something went wrong")
	}
	```
	output:
	```
	cleanup
	panic: something went wrong
	```

# recover()
It is a built-in function used to regain control of a panicking goroutine. 
```go
package main
import (
	"fmt"
)
func main() {
	// 1. Defer the recovery function immediately
	defer func() {
		if r := recover(); r != nil {
			fmt.Println("Successfully recovered from panic!")
			fmt.Println("Panic reason:", r)
		}
	}()
	fmt.Println("Starting the program...")
	// 2. Trigger a panic
	panic("something went critically wrong")
	// This line will never execute because causePanic interrupts normal flow
	fmt.Println("This line will not run.") 
}
```
output:
```
Starting the program...
Successfully recovered from panic!
Panic reason: something went critically wrong

```
