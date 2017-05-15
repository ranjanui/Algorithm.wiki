# Stack
* A stack is a linear Data structure
* It Organizes data in sequential order
* eg - Stack of plate in cafeteria
* Technical Example - Undo operation in Text Editor
* First addition to the stack - Bottom of the stack
* Recent addition to the stack - Top of the stack

### Operation of a Stack
* push(data) - add data
* pop() - removes most recently added data

### Implementation of Stack
#### Properties of Stack
* storage - that stores actual data for each instance of stack
* size - tell how many times data added to that instance of stack

```
function Stack () {
  this._size = 0;
  this._storage = {};
}
```

#### Method of Stack
##### push(data) - Shares among all the instances of stack
* Everytime data added, increase the size with 1
* Everytime data added, retain its order

