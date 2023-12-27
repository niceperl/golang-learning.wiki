Notes:
* Every Go program starts from a main function
* Go has a `return` keyword for returning values from a function
* When a function has no input parameters, use empty parentheses
* Example:
``` go
func div(num int, denom int) int {
    if denom == 0 {
        return 0
    }
    return num / denom
}
```
* A function declaration has four parts: 
  1. the keyword `func`, 
  2. the name of the function, 
  3. the input parameters, in parentheses, separated by commas, with the parameter name first and the type second
  4. the return type. 

* If 2 or more consecutive params are of the same type, `func div(num, denom int) int {`
* Go doesn’t have named and optional input parameters.
* If you want to emulate named and optional parameters, define a struct that has fields that match the desired parameters, and pass the struct to your function
* Go supports variadic parameters. The variadic parameter must be the last (or only) parameter in the input parameter list with `...` syntax
``` go
func addTo(base int, vals ...int) []int {
    out := make([]int, 0, len(vals))
    for _, v := range vals {
        out = append(out, base+v)
    }
    return out
}
```
* Go allows for multiple return values (without parentheses): `return num / denom, num % denom, nil`
* By convention, (if required) the `error` is always the last (or only) value returned from a function. If the function completes successfully, you return `nil` for the error’s value. 
* Go also allows you to specify names for your return values
``` go
func divAndRemainder(num, denom int) (result int, remainder int, err error) {
    if denom == 0 {
        err = errors.New("cannot divide by zero")
        return result, remainder, err
    }
    result, remainder = num/denom, num%denom
    return result, remainder, err
}
```
* functions in Go are values. The type of a function is built out of the keyword func and the types of the parameters and return values. This combination is called the signature of the function. Any function that has the exact same number and types of parameters and return values meets the type signature. You can declare a function variable:
``` go
var myFuncVariable func(string) int
```
* The default zero value for a function variable is `nil`
* Just like you can use the type keyword to define a struct, you can use it to define a function type:
``` go
type opFuncType func(int,int) int
var opMap = map[string]opFuncType {
    // same as before
}
```



