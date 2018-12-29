This class is automatically instanced by `gk::CoreApplication` and is accessible through:
- `gk::ApplicationStateStack::getInstance()` (everywhere)
- `m_stateStack` (in a derivated of `gk::ApplicationState`; this variable is a pointer)

### `T &push<T>(...)`

Push a new state in the stack.

Example:
```cpp
// MyState::MyState(int a, const char *str)
gk::ApplicationStateStack::getInstance().push<MyState>(5, "hello");
```

### `void pop()`

Pop the state on the top of the stack.
The state will be deleted when `clearDeletedStates()` is called.

### `void clearDeletedStates()`

Clears recently popped states.

### `ApplicationState &top() const`

Returns the state on the top of the stack.

### `bool empty() const`

Return `true` if the stack is empty.

### `std::size_t size() const`

Returns the amount of states in the stack.