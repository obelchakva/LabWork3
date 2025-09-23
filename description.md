# Description

## File "circ_list.h"

This file contains the definition of the circ_list class representing a circular linked list. Let's look at key implementation details:

### Node Structure

```
struct node
{
    T data;
    std::shared_ptr<node> next;
    std::shared_ptr<node> prev;
    ...
};
```
Here we define the structure of each node in the circular list, which includes three fields:

    T data: stores the actual data item of type T.
    std::shared_ptr<node> next: points to the next node.
    std::shared_ptr<node> prev: points to the previous node.

Using smart pointers allows automatic memory management by freeing nodes when necessary.
Constructors and Destructor

The following constructors are implemented:

- Default constructor.
- Constructor using an initializer list.
- Copy constructor.
- Move constructor.
- Destructor that clears memory.

For example, here's the copy constructor:
```
circ_list(const circ_list& other) : head(nullptr), lsize(0)
{    
	if (other.empty())    
	{
		return;
	}    
	std::shared_ptr<node> cur = other.head;    
	do    
	{        
		push_back(cur->data);        
		cur = cur->next;    
	}    
	while (cur != other.head);
}
```
It creates a deep copy of every element from the source list by adding them one-by-one via push_back.

### List Management Methods

The class provides methods like push_back, push_front, pop_back, and pop_front for inserting or removing elements:
void push_back(const T& value)
```
{    
	auto s = std::make_shared<node>(value);    
	if (empty())    
	{        
		head = s;        
		head->next = head;        
		head->prev = head;    
	}    
	else    
	{        
		s->next = head;        
		s->prev = head->prev;        
		head->prev->next = s;        
		head->prev = s;    
	}    
	++lsize;
}
```
When pushing an element to the back, a new node is created, links between existing nodes are updated accordingly, and the list's size increases.

Standard comparison operators (==, !=), iteration support, and element deletion mechanisms are also provided.

### Iterator Implementation

Iterators allow efficient traversal over the circular list. The iterator class has increment/decrement operations, dereferencing capabilities, and comparison logic:
```
class iterator
{
public:    
	iterator() : cur(nullptr) {}    
	explicit iterator(std::shared_ptr<node> node_ptr) : cur(node_ptr) {}    
	T& operator*() const    
	{        
		if (!cur)        
		{            
			throw std::runtime_error("Error: dereferencing a null iterator!");        
		}        
		return cur->data;    
	}    
	...
};
```
Dereferencing returns a reference to the data stored in the current node, ensuring safety checks prevent errors.

### Exception Handling

Methods include boundary checking and correct operation invocation by throwing exceptions when something goes wrong:
```
bool empty() const
{    
	return lsize == 0;
}
T& front()
{    
	if (empty())    
	{        
		throw std::out_of_range("Error: front called on empty list!");    
	}    
	return head->data;
}
```
The front() method throws an exception if it's invoked on an empty list, preventing undefined behavior.

## File test.cpp

File test.cpp serves as a testing framework for verifying container functionality using Google Test library.

Some tests examples:

### Testing Default Constructor
```
TEST(ConstructorTest, DefaultConstructor)
{
    circ_list<int> l;
    EXPECT_TRUE(l.empty());
    EXPECT_EQ(l.size(), 0);
}
```
Verifies creating an empty list works correctly, including proper initialization of size and emptiness state.

### Testing Iteration Behavior
```
TEST(IteratorsTest, Iterators)
{
    circ_list<int> l = {1, 2};
    auto it = l.begin();
    EXPECT_EQ(*it, 1);
    ++it;
    EXPECT_EQ(*it, 2);
    ++it;
    EXPECT_EQ(*it, 1); // Verifies cyclic nature
}
```
Tests iterator movement forward and backward, confirming cyclical properties.

### Testing Operations Over Lists
```
TEST(FuncTest, Push_Back)
{
    circ_list<int> l;
    l.push_back(1);
    l.push_back(2);
    EXPECT_EQ(l.front(), 1);
    EXPECT_EQ(l.back(), 2);
}
```
Adds elements to the back of the list and ensures the result matches expectations.

### Testing Exception Handling
```
TEST(ExceptionsTest, Exceptions)
{
    circ_list<int> l;
    EXPECT_THROW(l.front(), std::out_of_range);
    EXPECT_THROW(l.back(), std::out_of_range);
    EXPECT_THROW(l.pop_front(), std::out_of_range);
    EXPECT_THROW(l.pop_back(), std::out_of_range);
}
```
Ensures appropriate exceptions are thrown when trying to operate on an empty list.

## How It All Works Together?

The program follows these steps throughout the lifecycle of containers:

- Instances of lists are created using different constructors.
- Elements are added and modified within the list.
- Various modifications and deletions occur.
- Iterations and error handling scenarios are tested.

With comprehensive unit tests, we can ensure that each feature behaves exactly as specified. Using templates and standard libraries enhances code reusability and efficiency.

Thus, this implementation successfully solves the problem while adhering to cleanliness standards, supporting standardization, providing iterators, and robustly handling errors.



















