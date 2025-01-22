<h1>
  <span class="headline">Advanced Java Collections</span>
  <span class="subhead">TreeSet Class</span>
</h1>

**Learning objective:** By the end of this lesson, you'll be able to:
- Write code to implement and query `TreeSet` objects.
- Make design decisions on whether to choose `HashSet` or `TreeSet` for specific problems.

## The `TreeSet` class
`TreeSet` is a class in Java that is part of the `java.util` package. It uses a self-balancing Binary Search Tree (BST) based data structure to store elements in sorted order. It's purpose is to store unique elements in a sorted manner.

### Characteristics of `TreeSet` objects
1. **Sorted Order**: `TreeSet` elements are always sorted in ascending order by default or based on a custom comparator.
2. **No Duplicates**: `TreeSet` does not allow duplicate elements.
3. **Navigability**: Provides methods like `higher()`, `lower()`, `ceiling()`, and `floor()` for navigating elements.
4. **Null Restrictions**: Does not allow `null` values (unlike `HashSet`).
5. **Efficiency**: Operations such as add, remove, and search are performed in O(log n) time.

### Syntax to declare a `TreeSet` object
We can create a `TreeSet` object using its constructor as shown below:
```java
TreeSet<Type> setName = new TreeSet<>();
```
- **Type**: Specifies the type of elements to be stored (e.g., `String`, `Integer`, etc.).
- **setName**: The name of the TreeSet object.

Example:
```java
TreeSet<Integer> scores = new TreeSet<>();
```

## Commonly used methods of `TreeSet` class
- **`add(E e)`**: Adds the specified element to the set if it is not already present.
- **`remove(Object o)`**: Removes the specified element from the set.
- **`contains(Object o)`**: Checks if the set contains the specified element.
- **`size()`**: Returns the number of elements in the set.
- **`isEmpty()`**: Checks if the set is empty.
- **`first()`**: Retrieves the first (lowest) element in the set.
- **`last()`**: Retrieves the last (highest) element in the set.
- **`higher(E e)`**: Returns the least element strictly greater than the given element, or `null` if no such element exists.
- **`lower(E e)`**: Returns the greatest element strictly less than the given element, or `null` if no such element exists.
- **`pollFirst()`**: Retrieves and removes the first element.
- **`pollLast()`**: Retrieves and removes the last element.
- **`iterator()`**: Returns an iterator over the elements in ascending order.


## Demo of using `TreeSet` class to write programs
Let's write a program to demonstrate using a TreeSet to store and sort a collection of city names.

```java
import java.util.TreeSet;

public class TreeSetDemo {
    public static void main(String[] args) {
        // Create a TreeSet to store city names
        TreeSet<String> cities = new TreeSet<>();

        // Adding city names to the TreeSet
        cities.add("New York");
        cities.add("Los Angeles");
        cities.add("Chicago");
        cities.add("Houston");
        cities.add("Phoenix");

        // Adding a duplicate (ignored)
        cities.add("New York");

        // Display the TreeSet
        System.out.println("Cities (Sorted): " + cities);

        // Get the first and last city
        System.out.println("First City: " + cities.first());
        System.out.println("Last City: " + cities.last());

        // Check if a city exists
        String cityToCheck = "Houston";
        if (cities.contains(cityToCheck)) {
            System.out.println(cityToCheck + " is in the TreeSet.");
        }

        // Removing a city
        cities.remove("Chicago");
        System.out.println("After Removal: " + cities);

        // Iterating through the TreeSet
        System.out.println("Iterating over cities:");
        for (String city : cities) {
            System.out.println(city);
        }
    }
}
```

**Output:**
```
Cities (Sorted): [Chicago, Houston, Los Angeles, New York, Phoenix]
First City: Chicago
Last City: Phoenix
Houston is in the TreeSet.
After Removal: [Houston, Los Angeles, New York, Phoenix]
Iterating over cities:
Houston
Los Angeles
New York
Phoenix
```

## `HashSet` vs. `TreeSet`
| Feature                | `HashSet`                    | `TreeSet`                    |
|------------------------|-----------------------------|----------------------------|
| **Ordering**           | Unordered                  | Sorted (natural/comparator)|
| **Duplicates**         | Not Allowed                | Not Allowed                |
| **Performance (Add)**  | O(1) on average            | O(log n)                   |
| **Null values**        | Allows one `null` element  | Does not allow `null`      |
| **Navigability**       | Not supported              | Supported                  |
| **Thread safety**      | Not synchronized           | Not synchronized           |
| **Use cases**      | When we just need a collection of unique elements with fast performance, and ordering does not matter.           | When we need a collection of unique elements with sorting or navigability features.           |

## Final reflections
1. `TreeSet` automatically sorts its elements.
2. It does not allow `null` values, as null comparison breaks the natural order.
3. We use `TreeSet` or `HashSet` when sorted order or navigability is required.

## Independent practice
(20 min)

Write a program that stores a leaderboard of usernames and automatically keeps them sorted.
