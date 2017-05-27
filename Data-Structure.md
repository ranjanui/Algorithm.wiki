# Data Structure
* Data Structure is a way of collecting and organizing data in such a way that we can perform operations on these data in an effective way.
* anything that can store data can be called as a data structure, hence Integer, Float, Boolean, Char etc, all are data structures. They are known as Primitive Data Structures.
* Then we also have some complex Data Structures, which are used to store large and connected data, called Abstract Data Structure
1. Linked List
2. Tree
3. Graph
4. Stack, Queue etc

# Algorithm
* An algorithm is a finite set of instructions or logic, written in order, to accomplish a certain predefined task. 
* It's not an actual code or program, it's just a solution(logic) to a problem which can be expressed in high level description like pseudocode or flowchart.
* Performance of an algorithm is measured in terms of - 1. Time Complexity 2. Space Complexity

### Space Complexity
* The amount of memory required by an algorithm, during the course of its execution.
* An algorithm requires space for - Instruction space, Data space, Environment space

### Time Complexity
* It's a way to represent the amount of time needed by the program to run to completion. 
* The Time complexity of an algorithm commonly expressed in **Big O notation**.
* Time complexity is commonly measured by counting the number of an elementary function performed by the algorithm. since input data varies hence we usually use the **Worst-Case Time complexity**, that is maximum time taken by the algorithm or any input size.

### Calculating Time Complexity
* Most common metric to calculate time complexity is **Big O notation**.
* It removes all constant factors so that the running time can be calculated in the relation of N, where n tends to infinity.
* The time complexity of a single statement is a **constant**, as it can not be expressed in relation to N
```
statement;
``` 
* Time complexity of below algorithm is **Linear** and directly proportional to **N**
```
for(i=0; i<N; i++) {
  statement;
}
```

* Time complexity for below algorithm is **Quadratic**, and directly proportional to **N * N**
```
for(i=0; i<N; i++) {
  for(i=0; i<N; i++) {
    statement;
  }
}
```

* Time complexity for below algorithm is **log(N)**, as input getting half
```
while(low <= high) 
{
  mid = (low + high) / 2;
  if (target < list[mid])
    high = mid - 1;
  else if (target > list[mid])
    low = mid + 1;
  else break;
}
``

* we divide list into halves every time, but we repeat iteration N times, so the time complexity would be **N * log(N)**
```
void quicksort(int list[], int left, int right)
{
  int pivot = partition(list, left, right);
  quicksort(list, left, pivot - 1);
  quicksort(list, pivot + 1, right);
}
```