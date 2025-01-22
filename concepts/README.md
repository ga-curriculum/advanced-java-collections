<h1>
  <span class="headline">Advanced Java Collections</span>
  <span class="subhead">Concepts</span>
</h1>

**Learning objective:** By the end of this lesson, you'll be able to:
- Describe what sets, maps and hash tables are, and how they function.
- Differentiate between sets and maps in terms of structure and use cases


## Sets
A **Set** is a collection of unique elements. It does not allow duplicates and is commonly used when uniqueness of elements is required.

A real-world example of a collection of data that can be used to explain a **set** is a **classroom's list of distinct student hobbies**. Imagine a class of students where each student lists their hobbies:
- Student 1: Painting, Singing, Chess
- Student 2: Cricket, Chess, Singing
- Student 3: Reading, Cricket, Painting

If we want to know all the **unique hobbies** in the class, we can collect this information using a **set**.

### Key characteristics of a set:
1. **No Duplicates**:
   Sets automatically remove duplicates. For example, "Chess" or "Singing" being mentioned by multiple students would only appear once in the set.

2. **Unordered Collection**:
   The order in which hobbies are entered doesn't matter. A set is an unordered collection, so the unique hobbies could appear in any sequence.

3. **Real-World Operations**:
   - Union: Combine hobbies from two classes to see all unique hobbies in both classes.
   - Intersection: Find common hobbies shared among groups of students.
   - Difference: Identify hobbies unique to one group that are not present in another.

In this case, the set of hobbies from the students would be:  
`{"Painting", "Singing", "Chess", "Cricket", "Reading"}` 


## Maps
A **Map** is a collection of key-value pairs where each key is unique. Maps are often used for associative arrays or dictionaries.

A real-world example of a collection of data that can be used to explain a **map** is a phone directory.

A phone directory maps each person's name (a **key**) to their phone number (a **value**). Each name uniquely identifies a phone number, creating a key-value pair.

### Key characteristics of a map:
1. **Key-Value Pairing**:
   Each person's name (key) is associated with a single phone number (value).

   Example map:
   ```
       "Alice": "+1234567890",
       "Bob": "+9876543210",
       "Charlie": "+1122334455"
   ```

2. **Fast Lookups**:
   With a map, we can quickly find Bob's phone number by using his name as a key.

   For instance: `map["Bob"]` → `"+9876543210"`

3. **Unique Keys**:
   Names in the phone directory are unique. If a name (key) is re-added, the previous entry is updated.

   Example:
   If "Alice" gets a new phone number, updating the map with:
   `map["Alice"] = "+1222333444"` 
   overwrites the old value.

4. **Usefulness**:
   Maps are ideal for scenarios where a lookup based on a key (for example, a name, an ID, or a word) is needed frequently.

A **map** is also called a dictionary in some languages.

## Sets vs. Maps
| Feature              | Set                            | Map                                 |
|----------------------|--------------------------------|-------------------------------------|
| **Purpose**          | Store unique elements         | Store key-value pairs              |
| **Uniqueness**       | All elements are unique       | Keys are unique; values can repeat |
| **Null Handling**    | Allows one `null` value       | Allows one `null` key in HashMap   |

## Hash Tables

**Hashing** is the process of transforming any given string of characters into another value, usually numeric or hexadecimal. A hash function takes a string as an input and generates a new value, known as a **hash value** or simply a **hash**, according to a mathematical hashing algorithm. Hash is shorter, fixed-length value that is easier to represent the original string. Hashing mechanism is similar to encryption. However, converting hash codes to their original value is an impossible task to perform. This is the main difference between encryption and hashing. To prevent the conversion of a hash back into the original key, a good hash mechanism always uses a one-way hashing algorithm.

The most popular use of hashing is for implementing a data structure called **hash tables** that is used to store key-value pairs efficiently. 

During an **insertion** operation, when a key-value pair is supplied to a hash table:
- **Step 1**: Its internal hashing method takes the **key** as the input and provides a numeric hash as the output. The key is then discarded.
- **Step 2**: This hash value is internally used as **index** for a memory location or slot called **bucket**, in a linear array-like data structure.
- **Step 3**: The "value" of the key-value pair is then inserted in the bucket specified by the **index**. 

During a **retrieval** operation, when the original key of the key-value pair is supplied to the hash table:
- **Step 1**: The same internal hashing method is used to convert the provided **key** into a bucket's **index**.
- **Step 2**: The **value** stored in the bucket number matching the **index** is retrieved and returned.

![How a key-value pair collection is converted into a hash table](./assets/HashTable.png)

In simple words, a **hash table** is a data structure used to store key-value pairs efficiently, as it stores only values and eliminates the need to allocate additional memory spaces for all the keys. Instead, it uses a numeric index (representing the sequence number in a sequential data structure like array) or a hexadecimal address (representing an address in the computer's physical memory) in place of the Key. An internal hashing mechanism takes care of deducing the index or address during runtime, whenever a key is supplied for insertion, retrieval, deletion or replacement of a stored value.



