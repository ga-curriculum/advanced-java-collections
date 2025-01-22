<h1>
  <span class="headline">Advanced Java Collections</span>
  <span class="subhead">HashMap Class</span>
</h1>

**Learning objective:** By the end of this lesson, you'll be able to write code to implement and query `HashMap` objects.

## The `HashMap` class
`HashMap` is a class in Java, part of the `java.util` package. It represents a collection of key-value pairs.It's purpose is to store and retrieve data using a unique key. It uses a hash table as the underlying data structure, and it leverages hashing techniques to make operations like insertion and lookup efficient.

### Characteristics of `HashMap` objects
1. **Key-Value Pairs**: Stores data in the form of a key-value mapping.
2. **No Duplicates in Keys**: Keys must be unique, but values can be duplicated.
3. **Null Handling**: Allows a single `null` key and multiple `null` values.
4. **Unordered**: The elements are not stored in any predictable order.
5. **Efficiency**: Performs operations like `put()`, `get()`, and `remove()` in constant time on average.

### Syntax to declare a `HashMap` object
We can create a `HashMap` object using its constructor as follows:
```java
HashMap<KeyType, ValueType> mapName = new HashMap<>();
```
- **KeyType**: The type of keys (e.g., `String`, `Integer`).
- **ValueType**: The type of values associated with keys.

**Example:**
```java
HashMap<Integer, String> studentMap = new HashMap<>();
HashMap<String, Double> productPrices = new HashMap<>();
```

## Commonly used methods of `HashMap` class
- **`put(K key, V value)`**: Adds a key-value pair to the map, or updates the value if the key already exists.
- **`get(Object key)`**:Retrieves the value associated with the specified key.
- **getOrDefault(Object key, V defaultValue)**: Returns the value to which the specified key is mapped, or `defaultValue` if this map contains no mapping for the key.
- **`remove(Object key)`**: Removes the mapping for the specified key.
- **`containsKey(Object key)`**: Checks if the map contains the specified key.
- **`containsValue(Object value)`**: Checks if the map contains the specified value.
- **`size()`**: Returns the number of key-value pairs in the map.
- **`isEmpty()`**: Checks if the map is empty.
- **`keySet()`**: Returns a `Set` view of all the keys.
- **`values()`**: Returns a `Collection` view of all the values.
- **`entrySet()`**: Returns a `Set` view of all key-value pairs (as `Map.Entry`).
- **`clear()`**: Removes all mappings from the map.

## Demo using `HashMap` class to write programs
Let's create a program to manage a product catalog, where each product has a unique ID (key) and a product name (value).

```java
import java.util.HashMap;

public class HashMapDemo {
    public static void main(String[] args) {
        // Create a HashMap to store product IDs and names
        HashMap<Integer, String> productCatalog = new HashMap<>();

        // Adding products to the catalog
        productCatalog.put(101, "Laptop");
        productCatalog.put(102, "Smartphone");
        productCatalog.put(103, "Tablet");

        // Displaying the product catalog
        System.out.println("Product Catalog: " + productCatalog);

        // Retrieve a product by ID
        int productId = 102;
        String productName = productCatalog.get(productId);
        System.out.println("Product with ID " + productId + ": " + productName);

        // Check if a product exists by ID
        int checkId = 104;
        if (productCatalog.containsKey(checkId)) {
            System.out.println("Product with ID " + checkId + " exists.");
        } else {
            System.out.println("Product with ID " + checkId + " does not exist.");
        }

        // Remove a product
        productCatalog.remove(103);
        System.out.println("After removal: " + productCatalog);

        // Iterating through the HashMap
        System.out.println("Iterating through the catalog:");
        for (HashMap.Entry<Integer, String> entry : productCatalog.entrySet()) {
            System.out.println("ID: " + entry.getKey() + ", Name: " + entry.getValue());
        }
    }
}
```

**Output:**
```
Product Catalog: {101=Laptop, 102=Smartphone, 103=Tablet}
Product with ID 102: Smartphone
Product with ID 104 does not exist.
After removal: {101=Laptop, 102=Smartphone}
Iterating through the catalog:
ID: 101, Name: Laptop
ID: 102, Name: Smartphone
```

## Final reflections
1. `HashMap` is excellent for storing key-value pairs with fast access and updates.
2. It does not guarantee any specific order of elements.
3. Null values, and a single null key are allowed.
4. `getOrDefault()` is useful for managing default values during lookups.
5. We can use `keySet()` and `entrySet()` to iterate over keys or key-value pairs efficiently.

## Independent practice

(20 min)

Write a program to count the frequency of each word in a paragraph using a `HashMap`. Use the `getOrDefault()` method to handle cases where the word is not already present in the map.

#### Example Paragraph:
```text
This is a sample paragraph. This paragraph is simple and short.