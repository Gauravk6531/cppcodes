# LeetCode 162 – Find Peak Element

**Difficulty:** Medium  
**Topic:** Binary Search  
**Time Complexity:** O(log n)  
**Space Complexity:** O(1)

## 1. Problem Statement

Given an integer array `nums`, find a peak element and return its index.

A peak element is an element that is strictly greater than its neighbours.

- `nums[i] > nums[i-1]`
- `nums[i] > nums[i+1]`

You can assume that elements outside the array are negative infinity (`-∞`).

If multiple peaks exist, return the index of any one of them.

**Constraint:** The algorithm must run in O(log n) time.

## 2. Example

**Input:**
```cpp
nums = [1, 2, 3, 1]
```

**Output:**
```cpp
2
```

**Explanation:** `nums[2] = 3` is greater than both its neighbours (2 and 1).

Another example:

```cpp
nums = [1, 2, 1, 3, 5, 6, 4]
```

Possible outputs: `1` or `5`.

## 3. Approach – Binary Search

The array is **NOT sorted**, but we can still apply binary search.

The key idea is to compare the middle element with its right neighbour.

### Case 1: Going downhill

```cpp
nums[mid] > nums[mid + 1]
```

- We are on a downhill slope.
- A peak exists at `mid` or somewhere on the left.
- Therefore:

```cpp
high = mid;
```

### Case 2: Going uphill

```cpp
nums[mid] < nums[mid + 1]
```

- We are on an uphill slope.
- A peak must exist somewhere on the right.
- Therefore:

```cpp
low = mid + 1;
```

**Important:** We don't need to check both neighbours. Comparing `nums[mid]` and `nums[mid+1]` is sufficient.

## 4. C++ Code

```cpp
class Solution {
public:
    int findPeakElement(vector<int>& nums) {
        int high = nums.size() - 1;
        int low = 0;

        while(high > low) {
            int mid = low + (high - low) / 2;

            if (nums[mid] > nums[mid+1]) {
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

## 5. Dry Run

**Input:**

```cpp
nums = [1, 2, 1, 3, 5, 6, 4]
```

| Iteration | Low | High | Mid | Comparison | Action |
|---|---:|---:|---:|---|---|
| 1 | 0 | 6 | 3 | 3 < 5 | low = 4 |
| 2 | 4 | 6 | 5 | 6 > 4 | high = 5 |
| 3 | 4 | 5 | 4 | 5 < 6 | low = 5 |

Finally:

```cpp
return 5;
```

**Output:** `5`

`nums[5] = 6` is a peak element.

## 6. Important Concepts to Remember

1. Binary search can work on an unsorted array when a useful property allows us to eliminate half the search space.
2. We use the slope (increasing or decreasing) to decide the search direction.
3. Use the safe midpoint formula:

```cpp
int mid = low + (high - low) / 2;
```

4. Use `while(low < high)` or `while(high > low)`.
5. When `low == high`, the remaining index is the peak.

## 7. Why No Out-of-Bounds Error?

We access:

```cpp
nums[mid + 1]
```

But the loop condition is:

```cpp
while(high > low)
```

Since `mid` is always less than `high`, and `high` is at most `nums.size() - 1`, `mid + 1` is always a valid index.

We also don't access `nums[mid - 1]`, avoiding the negative-index problem.

## 8. Complexity Analysis

| Complexity | Value | Reason |
|---|---|---|
| Time | O(log n) | Search space is halved each iteration. |
| Space | O(1) | Only a few variables are used. |

## 9. Quick Revision

**Question:** Is the array sorted?

Answer: No.

**Question:** Why does binary search work?

Answer: Because comparing adjacent elements tells us which direction guarantees a peak.

**Question:** If `nums[mid] > nums[mid+1]`, which direction?

Answer: Left, including `mid`.

**Question:** If `nums[mid] < nums[mid+1]`, which direction?

Answer: Right, starting from `mid + 1`.

**Question:** When does the loop stop?

Answer: When `low == high`.

**Final takeaway:** Find the peak using the direction of the slope, not by searching for the maximum value in the entire array.