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



