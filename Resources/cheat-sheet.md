# ⚡ Quick Coding Cheat Sheet (Java)

A reference for the most common code snippets you'll need during a coding test.

## 🧵 String Operations
```java
// Reverse a String
String rev = new StringBuilder(str).reverse().toString();

// Check Palindrome
boolean isPal = str.equals(new StringBuilder(str).reverse().toString());

// Frequency Map (Java 8)
Map<Character, Long> freq = str.chars()
    .mapToObj(c -> (char) c)
    .collect(Collectors.groupingBy(Function.identity(), Collectors.counting()));
```

## 🔢 Array Operations
```java
// Find Max
int max = Arrays.stream(arr).max().getAsInt();

// Sort Array
Arrays.sort(arr);

// Remove Duplicates (using Set)
Set<Integer> set = new HashSet<>(Arrays.asList(arr));
```

## 🗄️ SQL Patterns
```sql
-- Nth Highest Salary
SELECT DISTINCT Salary FROM Employee E1 
WHERE N-1 = (SELECT COUNT(DISTINCT Salary) FROM Employee E2 WHERE E2.Salary > E1.Salary);

-- Find Duplicates
SELECT Name, COUNT(Name) FROM Users GROUP BY Name HAVING COUNT(Name) > 1;

-- Joins
SELECT E.Name, D.DeptName FROM Employee E INNER JOIN Department D ON E.DeptId = D.Id;
```

## ⚛️ React Hooks
```javascript
// State
const [count, setCount] = useState(0);

// Effect (Mount/Update)
useEffect(() => {
  console.log("Mounted");
  return () => console.log("Unmounted");
}, [dependency]);
```

---
**Tip:** Memorize these basic patterns so you don't waste time on syntax during the test.
