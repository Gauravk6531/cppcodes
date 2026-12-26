## LeetCode 852 – Peak Index in a Mountain Array

**Problem:** Given a mountain array, find and return the index of its peak element (maximum element).

### Approach: Binary Search (Slope Comparison)

A mountain array has:
- Increasing slope before the peak.
- Decreasing slope after the peak.

**Logic:**
1. Initialize `low = 0`, `high = arr.size() - 1`.
2. Calculate `mid = low + (high - low) / 2`.
3. If `arr[mid] > arr[mid+1]`:
   - We are on the decreasing slope or at the peak.
   - Move left: `high = mid`.
4. Otherwise:
   - We are on the increasing slope.
   - Move right: `low = mid + 1`.
5. When `low == high`, the peak index is found.
6. Return `low`.

### C++ Code

```cpp
class Solution {
public:
    int peakIndexInMountainArray(vector<int>& arr) {
        int high = arr.size() - 1;
        int low = 0;

        while (high > low) {
            int mid = low + (high - low) / 2;

            if (arr[mid] > arr[mid + 1]) {
                high = mid;
            }
            else {
                low = mid + 1;
            }
        }

        return low;
    }
};
```

### Dry Run

**Input:** `arr = [0, 2, 5, 3, 1]`

| low | high | mid | Comparison | Update |
|---:|---:|---:|---|---|
| 0 | 4 | 2 | 5 > 3 | high = 2 |
| 0 | 2 | 1 | 2 < 5 | low = 2 |

Now `low == high == 2`.

**Output:** `2`

### Complexity
- **Time:** O(log n) – Binary search.
- **Space:** O(1) – Constant extra space.

### Important Learnings
1. Binary search can find a peak using slope comparison.
2. Increasing slope → search right.
3. Decreasing slope → search left (including mid).
4. Use `while (low < high)` when narrowing the search to one candidate.
5. When the loop terminates, `low == high`, so return `low` (or `high`).
6. `mid + 1` is safe because `mid < high` inside the loop.

**Pattern:** Binary Search on a Mountain Array / Finding a Transition Point.