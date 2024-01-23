Declaring Functions:
The basic syntax for declaring a function in Swift is as follows:

swift
Copy code
func functionName(parameters: ParameterType) -> ReturnType {
    // Function body
    return someValue
}
Function Name: A descriptive name for the function, following Swift's naming conventions.
Parameters: Input values that the function can accept. These are enclosed in parentheses and separated by commas.
Return Type: The data type of the value the function returns. If a function doesn't return a value, use Void or omit the return type.
Example of a Simple Function:
swift
Copy code
func greet(name: String) -> String {
    return "Hello, \(name)!"
}

let greeting = greet(name: "John")
print(greeting)
Parameters:
Functions can have multiple parameters, each with its own data type. You can also provide default values for parameters, making them optional.

swift
Copy code
func addNumbers(a: Int, b: Int = 0) -> Int {
    return a + b
}

let result = addNumbers(a: 5) // Result is 5
Return Types:
Functions in Swift can return values using the return keyword. If a function doesn't return a value, you can omit the return type or use Void.

swift
Copy code
func noReturnValue() {
    // Function with no return value
}

func multiply(a: Int, b: Int) -> Int {
    return a * b
}
External and Internal Parameter Names:
You can specify both external and internal parameter names for a function. External parameter names are used when calling the function, while internal names are used within the function body.

swift
Copy code
func calculateSum(of a: Int, and b: Int) -> Int {
    return a + b
}

let sum = calculateSum(of: 3, and: 4) // External names are used when calling
Variadic Parameters:
Functions can accept a variable number of parameters using variadic parameters. These are denoted by appending ... to the parameter's type.

swift
Copy code
func average(_ numbers: Double...) -> Double {
    let total = numbers.reduce(0.0, +)
    return total / Double(numbers.count)
}

let avg = average(1.0, 2.0, 3.0, 4.0) // Average is 2.5
In-Out Parameters:
You can modify the value of a parameter outside the function by using the inout keyword.

swift
Copy code
func increment(_ value: inout Int) {
    value += 1
}

var number = 5
increment(&number) // Now, 'number' is 6
Nested Functions:
Swift allows the definition of functions inside other functions. These nested functions are only accessible within the outer function.

swift
Copy code
func outerFunction() -> String {
    func innerFunction() {
        // Code for the inner function
    }
    
    // Code for the outer function
    return "Result"
}
Function Overloading:
Swift supports function overloading, which allows you to define multiple functions with the same name but different parameter types or numbers of parameters.

swift
Copy code
func greet(person: String) -> String {
    return "Hello, \(person)!"
}

func greet(person: String, from location: String) -> String {
    return "Hello, \(person)! Welcome to \(location)."
}