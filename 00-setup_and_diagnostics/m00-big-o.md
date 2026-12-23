## Big-O basics

**n is the size of the input** (for example, 1,000 sensor readings). It is not the complexity, and it is not the value being searched for.

**Big-O describes how the number of steps grows as n grows.** It is a good description for large n. For small n, a constant or a smaller term can dominate: in 3n² + 100n + 5,000 at n = 10, the 5,000 is the biggest term.

### Method

1. Count the iterations of each loop as a function of n.
2. Combine them: nested loops multiply (when the inner count doesn't depend on the outer variable), loops one after another add.
3. Drop the smaller terms, because they become negligible as n grows.
4. Drop constant factors, because they cancel in the ratio between two sizes. They do not become negligible: n²/4 is always a quarter of n².
5. Check with the doubling test: what happens to the count when n doubles?

If the inner count depends on the outer variable, add up the rows instead: `j = i + 1` gives (n-1) + ... + 1 + 0 = n(n-1)/2.

### Patterns

| Loop | Iterations | Big-O | When n doubles |
|---|---|---|---|
| `i *= 2` or `i /= 2` | about log2(n) | O(log n) | one more step |
| `i++` | n | O(n) | ×2 |
| `i += 2` | n/2 | O(n) | ×2 |
| `i++` with `j *= 2` inside | n × log2(n) | O(n log n) | slightly more than ×2 |
| `i++` with `j` from 0 to n inside | n² | O(n²) | ×4 |
| `i++` with `j = i + 1` to n inside | n(n-1)/2 | O(n²) | about ×4 |
| `i++` with `j < 1000` inside | 1000n | O(n) | ×2 |

Why `i *= 2` is log n: after k iterations i = 2^k, and the loop stops when 2^k reaches n, so k = log2(n).

### Searching for a value

- **Unsorted array, linear search:** up to n comparisons, O(n).
- **Sorted array, binary search:** each comparison halves what is left, so n / 2^k = 1 gives k = log2(n), O(log n). About 10 comparisons for 1,000 elements and about 20 for 1,000,000.

### Mistakes I made

- Called n the complexity, and later the searched value. It is the input size.
- Guessed sqrt(n) for `i *= 2` from one example. n = 16 gives 4 for both, n = 64 gives 6 against 8, so test a second size.
- Multiplied two loops that run one after another. n² + n is O(n²), not O(n³).
- Stopped too early: O(n/2) is O(n), and O(n² + log n) is O(n²).
- Treated log n as a constant. It keeps growing, so O(n log n) is not O(n).

### Review questions (answer without looking up)

1. What is n, and what does O(n) tell you?
2. Why can you drop the 3 in 3n², and why can you drop the 100n in 3n² + 100n?
3. Why does `i *= 2` give log n, while `i += 2` gives n?
4. When do you add loop counts, and when do you multiply them?

