# LeetCode 153 – Find Minimum in Rotated Sorted Array

**Difficulty:** Medium  
**Topic:** Binary Search  
**Time Complexity:** O(log n)  
**Space Complexity:** O(1)

## 1. Problem Statement

Suppose an array of length `n`, sorted in ascending order, is rotated between 1 and `n` times.

Given the rotated sorted array `nums`, return the minimum element.

You must solve the problem in O(log n) time.

**Important:** All elements are unique.

## 2. Examples

**Example 1:**

Input:
```cpp
nums = [3,4,5,1,2]
```

Output:
```cpp
1
```

Explanation: The original sorted array was `[1,2,3,4,5]`. After rotation, the minimum element is `1`.

**Example 2:**

Input:
```cpp
nums = [4,5,6,7,0,1,2]
```

Output:
```cpp
0
```

**Example 3:**

Input:
```cpp
nums = [11,13,15,17]
```

Output:
```cpp
11
```

Explanation: The array is already sorted, so the first element is the minimum.

## 3. Approach – Binary Search

### Key Observation

The array is originally sorted but has been rotated.

Example:

```cpp
[4, 5, 6, 7, 0, 1, 2]
```

There are two sorted portions:

- First portion: `[4, 5, 6, 7]`
- Second portion: `[0, 1, 2]`

We need to identify which portion contains the minimum element.

### Binary Search Logic

Compare the middle element with the last element:

```cpp
nums[mid] < nums[high]
```

**Case 1: `nums[mid] < nums[high]`**

- The right portion is sorted.
- The minimum is at `mid` or somewhere on its left.
- Update:

```cpp
high = mid;
```

**Case 2: `nums[mid] > nums[high]`**

- The rotation point is on the right side.
- The minimum is somewhere on the right.
- Update:

```cpp
low = mid + 1;
```

## 4. C++ Solution

```cpp
class Solution {
public:
    int findMin(vector<int>& nums) {
        int low = 0;
        int high = nums.size() - 1;

        while (low < high) {
            int mid = low + (high - low) / 2;

            if (nums[mid] < nums[high]) {
                high = mid;
            }
            else {
                low = mid + 1;
            }
        }

        return nums[low];
    }
};
```

## 5. Dry Run

Input:

```cpp
nums = [4, 5, 6, 7, 0, 1, 2]
```

| Iteration | Low | High | Mid | nums[mid] | nums[high] | Action |
|---|---:|---:|---:|---:|---:|---|
| 1 | 0 | 6 | 3 | 7 | 2 | low = 4 |
| 2 | 4 | 6 | 5 | 1 | 2 | high = 5 |
| 3 | 4 | 5 | 4 | 0 | 1 | high = 4 |

Now:

```cpp
low == high == 4
```

Return:

```cpp
nums[4] = 0;
```

Output: `0`

## 6. Edge Cases

| Input | Output | Explanation |
|---|---:|---|
| `[3,4,5,1,2]` | 1 | Rotated array |
| `[4,5,6,7,0,1,2]` | 0 | Rotated array |
| `[11,13,15,17]` | 11 | Already sorted |
| `[1]` | 1 | Single element |
| `[2,1]` | 1 | Two elements |

## 7. Common Mistakes

**Mistake 1: Comparing `nums[low]` with `nums[high]` to decide the direction.**

Instead, compare:

```cpp
nums[mid] < nums[high]
```

**Mistake 2: Using `high = mid - 1`.**

We use:

```cpp
high = mid;
```

Because `mid` itself could be the minimum element.

**Mistake 3: Using `low = mid`.**

This can cause an infinite loop. Use:

```cpp
low = mid + 1;
```

## 8. Complexity Analysis

| Complexity | Value | Reason |
|---|---|---|
| Time | O(log n) | Search space is halved in every iteration. |
| Space | O(1) | Only a few variables are used. |

## 9. Quick Revision

1. Is the array sorted? Originally yes, but it is rotated.
2. Which elements do we compare? `nums[mid]` and `nums[high]`.
3. If `nums[mid] < nums[high]`? Move `high = mid`.
4. If `nums[mid] > nums[high]`? Move `low = mid + 1`.
5. When does the loop stop? When `low == high`.
6. What do we return? `nums[low]`.

**Final takeaway:** Use binary search to identify which sorted portion contains the minimum. Keep `mid` in the search range when it could itself be the answer.