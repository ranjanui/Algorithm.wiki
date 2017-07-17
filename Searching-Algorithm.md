## Linear Search
* Easier to program
* [3, 5, 9, 8, 16] search for 8
```
Loop 0 <- arr.length
  if 8 == arr[index]
     return index
```

```
var arr = [3, 5, 9, 8, 16]; //find 8
function linearSearch(ar, item) {
  for(var i=0; i<ar.length; i++) {
    if(item == ar[i]) {
       return i;
    }
  }
}
linearSearc(arr, 8); //3
```
* best case - 1
* Wrost case - n or O(n) - upper bound of the function

## Binary Search
* Applied for sorted array either in increasing or decreasing 
* [2, 6, 13, 21, 36, 47, 63, 81, 97]
* start element, end element and find middle element and come across with 3 cases
1. case1: item== A[mid]
2. case2: item< A[mid]
3. case3: item> A[mid]

```
BinarySearch(A, n, x) {
  start <- 0
  end <- n-1
  while(start <= end) {
    mid <- (start+end) /2
    if( x == A[mid]) {
      return mid
    } else if(x < A[mid]) {
      end <- mid -1
    } else {
      start <- mid +1
    }
  }
  return -1
}
```

```
var arr = [2, 6, 13, 21, 36, 47, 63, 81, 97];
//find x = 13
function binarySearch(ar, n, x) {
  var start = ar[0];
  var end = ar[n];
  var mid;
  while(start <= end) {
    mid = (start+end) / 2;
    if(x == mid) {
      return mid;
    } else if(x < mid) {
      end = mid -1;
    } else {
      start = mid +1;
    }
  }
}
binarySearch(arr, arr.length-1, 13);
```

* Best case - 1
* Wrost case - O(log(n))

