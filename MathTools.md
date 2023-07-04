A static class that contains math tools.

***

### Operations

`public enum Operations`

Consists of different mathematical operations that can be used by one or more functions.

***

### PerformOperation

`public static float PerformOperation(this float input, Operations operation, float editAmount)`

Performs the given operation `operation` on the inputted value `input` by the amount `editAmount`.

***

### GetOpposite

`public static Operations GetOpposite(this Operations operation)`

Gets the opposite operation of the inputted `operation` (if applicable).