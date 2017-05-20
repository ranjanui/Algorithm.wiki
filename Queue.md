# Queue
* Linear Data Structure
* Unlike stack, Queue deletes only the oldest data
* Practical Example - Event loop of web browser

### Operation on Queue
#### enqueue(data) - adds data to queue
#### dequeue() - removes data from queue

### Implementation of Queue
#### Properties of a Queue
```
function Queue() {
  this._oldestIndex = 1;
  this._newestIndex = 1;
  this._storage = {};
}
```

#### Methods of a Queue
##### size()
* Retains correct size of queue
* Retains correct range of keys for queue

```
Queue.prototype.size = function() {
  return this._newestIndex - this._oldestIndex;
}
```
##### enqueue(data)
##### dequeue()
