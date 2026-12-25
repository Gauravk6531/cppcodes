## LeetCode 69 – Sqrt(x)

**Problem:** Given a non-negative integer `x`, return the integer square root of `x` (floor value). Do not use built-in square root functions.

### Approach: Binary Search

- **Search Space:** `low = 1`, `high = x`
- Find `mid = low + (high - low) / 2`.
- If `mid * mid == x` → return `mid`.
- If `mid * mid < x` → store `mid` in `ans` and search right (`low = mid + 1`).
- If `mid * mid > x` → search left (`high = mid - 1`).
- Return `ans` when the loop ends.

### C++ Code

```cpp
class Solution {
public:
    int mySqrt(int x) {
        int low = 1;
        int high = x;
        int ans = 0;

        while (low <= high) {
            int mid = low + (high - low) / 2;

            if (1LL * mid * mid == x) {
                return mid;
            }
            else if (1LL * mid * mid < x) {
                ans = mid;
                low = mid + 1;
            }
            else {
                high = mid - 1;
            }
        }

        return ans;
    }
};
```

### Dry Run

**Input:** `x = 10`

| low | high | mid | mid² | Action |
|---:|---:|---:|---:|---|
| 1 | 10 | 5 | 25 | Search left |
| 1 | 4 | 2 | 4 | ans = 2, search right |
| 3 | 4 | 3 | 9 | ans = 3, search right |
| 4 | 4 | 4 | 16 | Search left |

**Output:** `3`


### Important Edge Cases
- `x = 0` → return `0`.
- `x = 1` → return `1`.
- Non-perfect square (e.g., `x = 10`) → return `3`.
- Large values → prevent integer overflow.

### Complexity
- **Time:** O(log x) – Binary search.
- **Space:** O(1) – Constant extra space.

### Key Learning
1. Binary search on an answer/search space.
2. Use `1LL * mid * mid` to prevent integer overflow.
3. Maintain `ans` to store the best valid answer found so far.
4. For floor square root, find the largest `mid` satisfying `mid * mid <= x`.