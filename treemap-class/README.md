<h1>
  <span class="headline">Advanced Java Collections</span>
  <span class="subhead">TreeMap Class</span>
</h1>

**Learning objective:** By the end of this lesson, you'll be able to:
- Write code to implement and query `TreeMap` objects.
- Justify your choice of using `HashMap` or `TreeMap` for specific problems.

## The `TreeMap` class
`TreeMap` is a class in Java, part of the `java.util` package. The `TreeMap` class provides a self-balancing Binary Search Tree (BST) based data structure to store key-value pairs in sorted order of keys. It automatically sorts keys based on their natural order (ascending). This enables efficient retrieval operations


### Characteristics of TreeMap Objects
1. **Key-Value Pairs**: Stores elements in key-value mapping.
2. **Sorted Order**: Keys are always maintained in sorted order.
3. **No Duplicate Keys**: Keys must be unique, but values can be duplicated.
4. **Navigable**: Supports operations to navigate subsets and ranges of keys.
5. **Null Handling**: Does not allow `null` keys (but allows multiple `null` values).

### Syntax to Declare a TreeMap Object
We can create a `TreeMap` object using its constructor as follows:
```java
TreeMap<KeyType, ValueType> mapName = new TreeMap<>();
```
- **KeyType**: The type of keys (e.g., `String`, `Integer`).
- **ValueType**: The type of values associated with keys.

**Examples:**
```java
TreeMap<Integer, String> studentMap = new TreeMap<>();
TreeMap<String, Double> productPrices = new TreeMap<>();
```

## Commonly used methods of `TreeMap` class
- **`put(K key, V value)`**: Adds a key-value pair or updates the value if the key already exists.
- **`get(Object key)`**: Retrieves the value associated with the specified key.
- **`remove(Object key)`**: Removes the mapping for the specified key.
- **`containsKey(Object key)`**: Checks if the map contains the specified key.
- **`containsValue(Object value)`**: Checks if the map contains the specified value.
- **`firstKey()`**: Returns the first (lowest) key.
- **`lastKey()`**: Returns the last (highest) key.
- **`headMap(K toKey)`**: Returns a view of the portion of the map whose keys are less than `toKey`.
- **`tailMap(K fromKey)`**: Returns a view of the portion of the map whose keys are greater or equal to `fromKey`.
- **`subMap(K fromKey, K toKey)`**: Returns a view of the portion of the map between `fromKey` and `toKey`.
- **`size()`**: Returns the number of key-value pairs in the map.
- **`clear()`**: Removes all mappings from the map.
- **`entrySet()`**: Returns a `Set` view of key-value pairs as `Map.Entry`.

## Using `TreeMap` class to write programs
Let's write a contact directory program to store and retrieve contacts where each contact name (key) maps to a phone number (value).

```java
import java.util.TreeMap;

public class TreeMapDemo {
    public static void main(String[] args) {
        // Create a TreeMap to store contacts
        TreeMap<String, String> contactDirectory = new TreeMap<>();

        // Adding contacts to the TreeMap
        contactDirectory.put("Alice", "123-456-7890");
        contactDirectory.put("Bob", "987-654-3210");
        contactDirectory.put("Charlie", "555-123-4567");

        // Displaying the contact directory
        System.out.println("Contact Directory: " + contactDirectory);

        // Retrieve a contact's phone number by name
        String name = "Alice";
        System.out.println("Phone number of " + name + ": " + contactDirectory.get(name));

        // Display the first and last contact
        System.out.println("First contact: " + contactDirectory.firstKey());
        System.out.println("Last contact: " + contactDirectory.lastKey());

        // Removing a contact
        contactDirectory.remove("Bob");
        System.out.println("After removal: " + contactDirectory);

        // Iterating through the TreeMap
        System.out.println("Iterating through contacts:");
        for (TreeMap.Entry<String, String> entry : contactDirectory.entrySet()) {
            System.out.println("Name: " + entry.getKey() + ", Phone: " + entry.getValue());
        }
    }
}
```

**Output:**
```
Contact Directory: {Alice=123-456-7890, Bob=987-654-3210, Charlie=555-123-4567}
Phone number of Alice: 123-456-7890
First contact: Alice
Last contact: Charlie
After removal: {Alice=123-456-7890, Charlie=555-123-4567}
Iterating through contacts:
Name: Alice, Phone: 123-456-7890
Name: Charlie, Phone: 555-123-4567
```

## `HashMap` vs. `TreeMap`
| Feature                | HashMap                                  | TreeMap                                   |
|---------------------------|------------------------------------------|------------------------------------------|
| **Order of Elements**     | No specific order                       | Sorted order of keys                     |
| **Performance**           | Faster operations (O(1) on average)     | Slower due to sorting (O(log n))         |
| **Null Handling**         | Allows one null key and multiple null values | Does not allow null keys (but allows null values) |
| **Use Case**              | Best for fast lookup operations         | Best when you need a sorted map          |
| **Implementation**        | Hash table                              | Self-balancing Binary Search Tree |

## Final reflections
1. `TreeMap` maintains the natural or custom order of keys, which can be leveraged for sorted maps.
2. `TreeMap` operations are slower than `HashMap` due to sorting overhead.
3. `TreeMap` is ideal when working with range-based views or ordered key-value pairs.
4. `TreeMap` does not support `null` keys but allows multiple `null` values.

## Independent practice
(20 min)

Write a program to create a dictionary where the keys are words and the values are their definitions. Ensure the dictionary remains sorted by word keys.

#### Example data:
|Words | Definitions|
|:----|:---|
|Apple|A fruit that is sweet and crisp.|
|Banana|A yellow tropical fruit.|
|Cherry|A small, round, and red fruit.|
