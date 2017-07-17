# Fibonacci
* 0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89, ...
```
//returning fibonacci of a number
function fibonacci(num) {
  var num1 = 0, num2 = 1, temp;
  for(var i=2; i<n; i++) {
    temp = num1+num2;
    num1 = num2;
    num2 = temp;
  }
  return temp;
}
```
```
//Using recursion
function fibonacci(number) {
  if (number < 1) return 0;
  if (number <= 2) return 1;
  return fibonacci(number - 1) + fibonacci(number - 2);
}
```
```
//returning complete array
function fibonacci(num) {
var num1 = 0, num2 = 1, result = [0, 1], temp;
  for(var i=2; i<n; i++) {
    temp = num1+num2;
    result.push(temp);
    num1 = num2;
    num2 = temp;
  }
  return result;
}
```

