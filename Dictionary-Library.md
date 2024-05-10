## Dictionary Library

### Introduction
The Dictionary Library provides functionality for managing a dictionary data structure in C, allowing users to store key-value pairs efficiently. This library is particularly useful for applications requiring fast lookup of values based on string keys, such as music players.

### Files
- **dictionary.h**: Header file containing function prototypes and struct definitions.
- **dictionary.c**: Source file containing the implementation of dictionary functions.

### Functions
#### `Dictionary* initDictionary(int size)`
- **Description**: Initializes a new dictionary with the specified size.
- **Parameters**:
  - `size`: Size of the dictionary.
- **Returns**: A pointer to the initialized dictionary.

#### `void insert(Dictionary *dict, const char *stringKey, struct Tone *tones, int numTones)`
- **Description**: Inserts a key-value pair into the dictionary.
- **Parameters**:
  - `dict`: Pointer to the dictionary.
  - `stringKey`: Key to be inserted.
  - `tones`: Array of tones to be associated with the key.
  - `numTones`: Number of tones in the array.
- **Returns**: Void.

#### `struct Tone* lookup(Dictionary *dict, const char *stringKey, int *numTones, struct DictionaryNode **node)`
- **Description**: Looks up the value associated with a given key in the dictionary.
- **Parameters**:
  - `dict`: Pointer to the dictionary.
  - `stringKey`: Key to be looked up.
  - `numTones`: Pointer to store the number of tones associated with the key.
  - `node`: Pointer to store the dictionary node associated with the key.
- **Returns**: Pointer to the array of tones associated with the key, or NULL if the key is not found.

#### `void setBlacklisted(struct DictionaryNode *node)`
- **Description**: Sets the blacklisted flag of the given node.
- **Parameters**:
  - `node`: Pointer to the dictionary node.
- **Returns**: Void.

#### `void unsetBlacklisted(struct DictionaryNode *node)`
- **Description**: Unsets the blacklisted flag of the given node.
- **Parameters**:
  - `node`: Pointer to the dictionary node.
- **Returns**: Void.

#### `int isBlacklisted(struct DictionaryNode *node)`
- **Description**: Checks if the given node is blacklisted.
- **Parameters**:
  - `node`: Pointer to the dictionary node.
- **Returns**: 1 if the node is blacklisted, 0 otherwise.

#### `int getDictSize()`
- **Description**: Returns the size of the dictionary.
- **Parameters**: None.
- **Returns**: Size of the dictionary.

#### `void freeDictionary(Dictionary *dict)`
- **Description**: Frees the memory allocated for the dictionary.
- **Parameters**:
  - `dict`: Pointer to the dictionary to be freed.
- **Returns**: Void.

### Structures
#### `struct DictionaryNode`
- **Description**: Represents a node in the dictionary.
- **Members**:
  - `stringKey`: Pointer to the string key.
  - `tones`: Pointer to an array of tones associated with the key.
  - `numTones`: Number of tones in the array.
  - `black_listed`: Flag indicating if the node is blacklisted.
  - `next`: Pointer to the next node in the linked list.

#### `struct Dictionary`
- **Description**: Represents the dictionary.
- **Members**:
  - `buckets`: Array of pointers to dictionary nodes (buckets).
  - `size`: Size of the dictionary.

### Usage
To use the Dictionary Library in your C project, include the header file "dictionary.h" and link the source file "dictionary.c". Then, you can initialize a dictionary, insert key-value pairs, look up values by keys, and free the dictionary memory when done.