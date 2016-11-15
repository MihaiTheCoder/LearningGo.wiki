# Packages

# GO aka GOLang

Go is an opiniated language, that tells you how to format code, and where to put the curly braces

If you don't follow the Go way of writing code, the code won't compile

First thing that every program needs is a package declaration

`package main` is special, by declaring `package main` we are telling the compiler to compile it as an standalone executable

#Main function
`func main` within main package is the first function that will be executed, like in C

`func main() {`

`}`

#First piece of code

Analyzing LearningGo/TestProj/src/Test1.go

```go
package main

const (
    first = "the first"
    second = "the second"
    third = "the third"
    firtNumber = 1 << (10 * iota)
    secondNumber
    thirdNumber
)

const (
    forthNumber = iota
)

func main()  {
    //println("Hello Go, is it me your looking for")
    var myInt int
    myInt = 42
    println(myInt)
    var myFloat32 float32 = 42.
    println(myFloat32)

    myString:= "Hello Go"
    println(myString);

    myComplex := complex(2, 3)
    println(myComplex)
    println(real(myComplex))
    println(imag(myComplex))

    println(firtNumber)
    println(secondNumber)
    println(thirdNumber)

    println(forthNumber)
}
```

## Constants

How you can declare constants in Go

```go
const Pi float64 = 3.14159265358979323846
const zero = 0.0         // untyped floating-point constant
const (
	size int64 = 1024
	eof        = -1  // untyped integer constant
)
const a, b, c = 3, 4, "foo"  // a = 3, b = 4, c = "foo", untyped integer and string constants
const u, v float32 = 0, 3    // u = 0.0, v = 3.0
```

So we can see 3 basic ways of declaring consts:

1. Standalone - one identifier, one value expression
2. parenthesized const - const ( ... )
3. Comma separated identifiers - const a,b,c ...

We can see also that we can let go infer the type, or we can declare the type manually

### Wild iota appears
Within a constant declaration, the predeclared identifier iota represents successive untyped integer constants. It is reset to 0 whenever the reserved word const appears in the source and increments after each ConstSpec

```go
const ( // iota is reset to 0
	c0 = iota  // c0 == 0
	c1 = iota  // c1 == 1
	c2 = iota  // c2 == 2
)

const ( // iota is reset to 0
	a = 1 << iota  // a == 1
	b = 1 << iota  // b == 2
	c = 3          // c == 3  (iota is not used but still incremented)
	d = 1 << iota  // d == 8
)

const ( // iota is reset to 0
	u         = iota * 42  // u == 0     (untyped integer constant)
	v float64 = iota * 42  // v == 42.0  (float64 constant)
	w         = iota * 42  // w == 84    (untyped integer constant)
)

const x = iota  // x == 0  (iota has been reset)
const y = iota  // y == 0  (iota has been reset)
```

## Declaring variables

```go
var myInt int //declare variable without initialization
var x=3 //outside of functions every variable must be declared with var because every statement must begin with a keyword
var myFloat32 float32 = 42. //myFloat variable of type float with value 42 "." is used to have the literal value as float
var i, j int = 1, 2 //i=1, j=2
k := 3 //short assignment statement can be used in place of a var
c, python, java := true, false, "no!" //c = true, python = false, java = "no"
```

##Data types
I will write only the part that is interesting:

1. There is no float, you have float32 and float64
2. `complex` is a core data type , with builtin functions to extract real and imaginary value
3. There is a string type

#Second code snippet - Collections
```go
package main

import "fmt"

func main() {
	myArray := [3]int{} //Array of size 3
	myArray[0] = 42
	myArray[1] = 27
	myArray[2] = 99

	fmt.Println(myArray)

	mySArray := [...]int{42, 77, 99} //Use array iniliazer to set the initial values, size is replaced with ... because we have the values
	fmt.Println(mySArray)
	fmt.Println(len(mySArray)) //len(array) -> Get the size/length of any collection

	mySlice := myArray[:] //Put the entire array in a slice (slice is a list, you can append elements to it)
	fmt.Println(mySlice)

	mySlice = append(mySlice, 100) //append to slice

	fmt.Println(mySlice)

	a := [5]int{1, 2, 3, 4, 5} //array
	s := a[1:4]                //slice with values 2,3,4
	s1 := a[2:]                // same as a[2 : len(a)] ->3,4,5
	s2 := a[:3]                // same as a[0 : 3] ->1,2,3
	fmt.Println(s)
	fmt.Println(s1)
	fmt.Println(s2)

	mySSlice := []float32{12., 15., 18.} //Declaring a slice (because we don't have the size, or the ...)
	fmt.Println(mySSlice)

	myOSlice := make([]float32, 100) //create a slice with an initial size of 100
	fmt.Println(myOSlice)

	myMap := make(map[int]string) //map(dictionary) -> key of type int, value of type string
	fmt.Println(myMap)
	myMap[42] = "Foo"
	myMap[12] = "Bar"

	fmt.Println(myMap)
	fmt.Println(myMap[10]) //Get[missingKey] ->Return default of string -> empty string
}
```

## Array/slice-List/map-Dictionary

* Array - contiguous memory block of fixed size
* slice - List - uses array in back, if you want to append to it, and the array is not big enough, it will create a new array, so appending one by one might be costly. In go they almost always use slice instead of arrays
* map - Dictionary - value of type x organized by keys of type y where every key must be unique

# Third Code Snippet - Branching

```go
package main

import (
	"strconv"
)

func main() {
	foo := 2

	if foo == 1 {
		println("bar")
	} else if foo == 2 {
		println("buz")
	} else {
		println("el patron")
	}

	if foo2 := 2; foo2 == 1 { // you can declare variable inside of if
		println("foo2 is 1")
	} else {
		println("foo2 is not 1")
	}

	switch foo3 := 1; foo { //you can declare variable inside of switch statement
	case 1:
		println(strconv.Itoa(foo3))
	}

	foo4 := 1

	switch { //You can make a switch where every condition might use a different condition with different variables
	case foo4 == 1:
		println("one")
	case foo > 2:
		println("two")
	}
}
```

# Code snippet Looping

```go
package main

func main() {
	for i := 1; i < 5; i++ { //classic
		println(i)
	}

	i := 0
	for { //infinite for loop
		i++
		println(i)
		if i >= 5 { //break the infinite -> Get out of loop
			break
		}
	}

	s := []string{"foo", "bar", "buz"} //slice
	for idx, v := range s {            //Foreach: range returns 2 results, index/value
		println(idx, v)
	}

	m := make(map[string]string)
	m["first"] = "foo"
	m["second"] = "bar"
	m["third"] = "buz"

	for k, v := range m { //Foreach over map, range returns key/value pair
		println(k, v)
	}
}
```
#Code snippet Functions

```go
package main

func main() {
	sayHello() //invoke function

	message := "Hello"
	sayHelloV2(message) //invoke function with value of message aka "Hello"

	//In sayHelloV2 we modify message variable
	//but here we still have the unmodified version
	//because message is passed as value
	println(message)

	//Pass variable address
	sayHelloV3(&message) //invoke function with the address of the message so that function may modify it

	//New message will be shown
	println(message)

	sayHelloV4("Hello", "from", "the", "other", "side") //invoke of variadic function

	println(add(1, 2, 3, 4, 5)) //invokation of function that retuns a single value

	numTerms, sum := addV2(1, 3, 5, 8) //invokation of a function that retuns multiple values

	println("Added: ", numTerms, " terms for total of ", sum)

	numTerms, sum = addV3(1, 3, 5, 9)

	println("Added: ", numTerms, " terms for total of ", sum)

	addFunc := func(terms ...int) (sum int) { //anonymous Function(lambda)
		for _, term := range terms {
			sum += term
		}
		return
	}

	println(addFunc(1, 5, 9))
}

func sayHello() { //basic functions that returns nothing, and has no parameters
	println("Hello")
}

func sayHelloV2(message string) { //Returns nothing, has one parameter of type string (passed by value)
	println(message)
	message = "El ciupi"
}

func sayHelloV3(message *string) { //Get parameter reference, so that we can update the original variable
	println(*message)
	*message = "Hello Go"
}

func sayHelloV4(messages ...string) { //Variadic func with variable number of parameters
	for _, message := range messages {
		println(message)
	}
}

func add(terms ...int) int { //variadic func that returns int
	result := 0
	for _, term := range terms {
		result += term
	}

	return result
}

func addV2(terms ...int) (int, int) { //func with multiple return values -> Returns 2 integers
	result := 0
	for _, term := range terms {
		result += term
	}
	return len(terms), result //len(terms) is the first value, result the second value returned
}

func addV3(terms ...int) (numTerms int, sum int) { //func with named return parameters
	for _, term := range terms {
		sum += term
	}
	numTerms = len(terms)
	return // we already said in the signatures that numTerms and sum will be returned
}
```

Interesting notes

1. If function doesn't return a value, you don't need to specify the return type (in other languages void)
2. You can have multiple returned values
3. There are variadic functions aka, functions with variable number of parameters
4. We have anonymous functions(lambdas), just copy paste a normal function to the value of a variable 

# Code Snipet - Structs

```go
package main

import "fmt"

func main() {
	foo := myStruct{} // create struct on stack
	foo.myField = "Bar"
	fmt.Println(foo.myField)

	//Composite literal
	fooV2 := myStruct{"barus"} //Must match the order of the fields
	fmt.Println(fooV2.myField)

	//create struct on heap instead of stack
	//new doesn't allow composite literal
	//Go does some magic with Garbage collection and you don't need to dereference the pointer
	//fooV3 is a pointer-> go will detect and dereference it if needed
	fooV3 := new(myStruct)
	fooV3.myField = "Baron"
	fmt.Println(foo.myField)

	fooV4 := &myStruct{"bar"} //Alternative to new(myStruct)
	fmt.Println(fooV4.myField)
	//& and new is the same thing in this case

	cFoo := newMyCompStruct() // invoke constructor function (normal function that creates a struct)
	cFoo.myMap["Ciupa"] = "Capra"
	fmt.Println(cFoo)

	mp := messagePrinter{"foo"}
	mp.printMessage()

	emp := messagePrinter{}
	emp.message = "foo"
	emp.printMessage()
}

type myStruct struct { //declare struct with name myStruct
	myField string //one field per line, myfield of type string
}

//constructor function -> pattern "new" + name of struct
func newMyCompStruct() *myCompStruct {
	result := myCompStruct{}
	result.myMap = map[string]string{}
	return &result
}

type myCompStruct struct {
	myMap map[string]string
}

type messagePrinter struct {
	message string
}

//First method -> Method on messagePrinter struct
func (mp *messagePrinter) printMessage() {
	println(mp.message)
}

type enhancedMessagePrinter struct {
	messagePrinter
}

```

Interesting points

1. There are no classes, only structs
2. structs don't have methods directly, rather you attach functions to structs
3. structs can be created on stack or on heap
4. There is no inheritance, no polymorphism, no OOP!!!
5. You have composition, here are more details: https://www.goinggo.net/2015/09/composition-with-go.html