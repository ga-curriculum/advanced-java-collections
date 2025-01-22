<h1>
  <span class="headline">Advanced Java Collections</span>
  <span class="subhead">Instructor Guide</span>
</h1>

## Solution code for `HashSet` Class independent practice task
```java
import java.util.HashSet;
import java.util.Scanner;

public class UniqueWordCounter {
    public static void main(String[] args) {
        // Input paragraph
        String paragraph = "This is a simple example. This example is simple and clear.";

        // Create a HashSet to store unique words
        HashSet<String> uniqueWords = new HashSet<>();

        // Split the paragraph into words using split method
        String[] words = paragraph.split("[ .,]+");

        // Add words to the HashSet in lowercase to handle case insensitivity
        for (String word : words) {
            uniqueWords.add(word.toLowerCase());
        }

        // Display unique words
        System.out.println("Unique words: " + uniqueWords);

        // Display the count of unique words
        System.out.println("Number of unique words: " + uniqueWords.size());
    }
}
```

**Output:**
```
Unique words: [and, this, clear, example, a, simple, is]
Number of unique words: 7
```

#### Explanations (if needed):
1. The `split` method splits the paragraph into words based on delimiters.
2. Words are added to the HashSet, converting them to lowercase to avoid duplication caused by case differences.
3. The `size()` method provides the count of unique words.


## Solution code for `TreeSet` Class independent practice task
```java
import java.util.Scanner;
import java.util.TreeSet;

public class UserLeaderboard {
    public static void main(String[] args) {
        // Create a TreeSet to store user names
        TreeSet<String> leaderboard = new TreeSet<>();

        // Adding user names
        leaderboard.add("player1");
        leaderboard.add("alphaX");
        leaderboard.add("zephyr");
        leaderboard.add("gamma99");

        // Display the leaderboard
        System.out.println("Leaderboard (Sorted): " + leaderboard);

        // Add a new user from input
        Scanner scanner = new Scanner(System.in);
        System.out.print("Enter a new username: ");
        String newUser = scanner.nextLine();
        if (leaderboard.add(newUser)) {
            System.out.println(newUser + " added to the leaderboard.");
        } else {
            System.out.println(newUser + " already exists in the leaderboard.");
        }

        // Display updated leaderboard
        System.out.println("Updated Leaderboard (Sorted): " + leaderboard);
    }
}
```

**Output Example:**
```
Leaderboard (Sorted): [alphaX, gamma99, player1, zephyr]
Enter a new username: betaMax
betaMax added to the leaderboard.
Updated Leaderboard (Sorted): [alphaX, betaMax, gamma99, player1, zephyr]
```

## Solution code for `HashMap` Class independent practice task
```java
import java.util.HashMap;

public class WordFrequency {
    public static void main(String[] args) {
        // Input paragraph
        String paragraph = "This is a sample paragraph. This paragraph is simple and short.";

        // Split the paragraph into words
        String[] words = paragraph.toLowerCase().split("[\\s,.]+");

        // Create a HashMap to store word frequencies
        HashMap<String, Integer> wordFrequency = new HashMap<>();

        // Count each word's frequency
        for (String word : words) {
            wordFrequency.put(word, wordFrequency.getOrDefault(word, 0) + 1);
        }

        // Display the word frequency map
        System.out.println("Word Frequencies:");
        for (HashMap.Entry<String, Integer> entry : wordFrequency.entrySet()) {
            System.out.println("Word: " + entry.getKey() + ", Frequency: " + entry.getValue());
        }
    }
}
```

**Output:**
```
Word Frequencies:
Word: this, Frequency: 2
Word: is, Frequency: 2
Word: a, Frequency: 1
Word: sample, Frequency: 1
Word: paragraph, Frequency: 2
Word: simple, Frequency: 1
Word: and, Frequency: 1
Word: short, Frequency: 1
```

#### Explanations (If needed):
1. The paragraph is split into words using a regular expression for spaces, commas, and periods.
2. Each word is converted to lowercase for consistent counting.
3. The `getOrDefault()` method ensures that we handle cases where the word is not already present in the map.

## Solution code for `TreeMap` Class independent practice task
```java
import java.util.TreeMap;

public class DictionaryDemo {
    public static void main(String[] args) {
        // Create a TreeMap to represent the dictionary
        TreeMap<String, String> dictionary = new TreeMap<>();

        // Adding words and definitions
        dictionary.put("Apple", "A fruit that is sweet and crisp.");
        dictionary.put("Banana", "A yellow tropical fruit.");
        dictionary.put("Cherry", "A small, round, and red fruit.");

        // Display the entire dictionary
        System.out.println("Dictionary: " + dictionary);

        // Retrieve a definition by word
        String word = "Banana";
        System.out.println("Definition of " + word + ": " + dictionary.get(word));

        // Display all words in sorted order
        System.out.println("All words (in sorted order):");
        for (String key : dictionary.keySet()) {
            System.out.println(key);
        }

        // Remove a word from the dictionary
        dictionary.remove("Cherry");
        System.out.println("After removal: " + dictionary);
    }
}
```

**Output:**
```
Dictionary: {Apple=A fruit that is sweet and crisp., Banana=A yellow tropical fruit., Cherry=A small, round, and red fruit.}
Definition of Banana: A yellow tropical fruit.
All words (in sorted order):
Apple
Banana
Cherry
After removal: {Apple=A fruit that is sweet and crisp., Banana=A yellow tropical fruit.}
```