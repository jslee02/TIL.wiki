## API Design

### Class constructor

#### Overloading constructors with the same prototype

```cpp
// not possible
void resize(int rows);
void resize(int cols);

// one solution using token enum type
enum NoChange_t { NoChange };
void resize(int rows, NoChange);
void resize(NoChange, int cols);
```

## Using STL

### Which way is better to fill elements into `std::vector`
Possible ways:
  * `resize()` + assign
  * `push_back()`
  * `reverse()` + `push_back()`
  * `emplace_back()`
  * `reserve()` + `emplace_back()`
Fastest: `reserve()` + `emplace_back()`
  * Rationale: [SO](http://stackoverflow.com/a/32200517/3122234)

### Fastest way to fill vector with a value
`std::fill(v.begin(), v.end(), value)`
  * Rationale: [SO](http://stackoverflow.com/a/8849789/3122234)

### Fastest or easiest way to fill vector with sequentially increasing values, starting with a value
`std::iota(v.begin(), v.end(), value)`
  * Rationale: [SO](http://stackoverflow.com/a/25475753/3122234)
