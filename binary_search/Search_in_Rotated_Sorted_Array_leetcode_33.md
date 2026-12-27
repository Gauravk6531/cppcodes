# LeetCode 33 – Search in Rotated Sorted Array

**Difficulty:** Medium  
**Topic:** Binary Search  
**Time Complexity:** O(log n)  
**Space Complexity:** O(1)

## 1. Problem Statement

Given an integer array `nums` sorted in ascending order with distinct values, it is rotated at an unknown pivot.

Given an integer `target`, return its index if it exists in the array. Otherwise, return `-1`.

You must write an algorithm with O(log n) runtime complexity.

## 2. Examples

**Example 1:**

Input:
```cpp
nums = [4,5,6,7,0,1,2]
target = 0
```

Output:
```cpp
4
```

Explanation: Target `0` is present at index `4`.

**Example 2:**

Input:
```cpp
nums = [4,5,6,7,0,1,2]
target = 3
```

Output:
```cpp
-1
```

Explanation: Target `3` is not present in the array.

**Example 3:**

Input:
```cpp
nums = [1]
target = 0
```

Output:
```cpp
-1
```

## 3. Approach – Modified Binary Search

### Key Observation

The array is rotated, but at least one half of the current search range will always be sorted.

Example:

```cpp
[4, 5, 6, 7, 0, 1, 2]
```

There are two sorted portions:

- Left portion: `[4, 5, 6, 7]`
- Right portion: `[0, 1, 2]`

Instead of directly applying normal binary search, we:

1. Find the middle element.
2. Identify which half is sorted.
3. Check whether the target belongs to that sorted half.
4. Eliminate the other half.
5. Repeat until the target is found or the search space becomes empty.

## 4. Binary Search Logic

### Case 1: Identify the sorted half

Check:

```cpp
nums[low] <= nums[mid]
```

If true, the **left half is sorted**.

Otherwise, the **right half is sorted**.

### Case 2: Left half is sorted

Condition:

```cpp
nums[low] <= nums[mid]
```

Check whether the target belongs to the left half:

```cpp
target >= nums[low] && target < nums[mid]
```

If true:

```cpp
high = mid - 1;
```

Otherwise:

```cpp
low = mid + 1;
```

### Case 3: Right half is sorted

If the left half is not sorted, the right half must be sorted.

Check whether the target belongs to the right half:

```cpp
target > nums[mid] && target <= nums[high]
```

If true:

```cpp
low = mid + 1;
```

Otherwise:

```cpp
high = mid - 1;
```

## 5. C++ Solution

```cpp
class Solution {
public:
    int search(vector<int>& nums, int target) {
        int low = 0;
        int high = nums.size() - 1;

        while (low <= high) {
            int mid = low + (high - low) / 2;

            if (nums[mid] == target) {
                return mid;
            }
            else if (nums[low] <= nums[mid]) {

                // Left half is sorted
                if (target >= nums[low] && target < nums[mid]) {
                    high = mid - 1;
                }
                else {
                    low = mid + 1;
                }
            }
            else {

                // Right half is sorted
                if (target > nums[mid] && target <= nums[high]) {
                    low = mid + 1;
                }
                else {
                    high = mid - 1;
                }
            }
        }

        return -1;
    }
};
```

## 6. Dry Run

**Input:**

```cpp
nums = [4,5,6,7,0,1,2]
target = 0
```

| Iteration | Low | High | Mid | nums[mid] | Sorted Half | Action |
|---|---:|---:|---:|---:|---|---|
| 1 | 0 | 6 | 3 | 7 | Left | Target is not in left half; low = 4 |
| 2 | 4 | 6 | 5 | 1 | Right | Target is not in right half; high = 4 |
| 3 | 4 | 4 | 4 | 0 | Target found | Return 4 |

**Output:**
```cpp
4
```

## 7. Important Conditions to Remember

| Condition | Meaning |
|---|---|
| `nums[low] <= nums[mid]` | Left half is sorted |
| `nums[low] > nums[mid]` | Right half is sorted |
| `target >= nums[low] && target < nums[mid]` | Target belongs to sorted left half |
| `target > nums[mid] && target <= nums[high]` | Target belongs to sorted right half |

**Important:** We use strict comparisons around `mid` in the target-range checks because `nums[mid] == target` has already been checked.

## 8. Common Mistakes

**Mistake 1: Checking the wrong elements to identify the sorted half.**

Incorrect:
```cpp
nums[low] < nums[high]
```

Correct:
```cpp
nums[low] <= nums[mid]
```

**Mistake 2: Incorrect pointer updates.**

Use:
```cpp
high = mid - 1;
low = mid + 1;
```

This ensures the search space shrinks.

**Mistake 3: Using `while(low < high)`.**

Use:
```cpp
while(low <= high)
```

This ensures the final remaining element is also checked.

**Mistake 4: Returning the wrong index.**

When the target is found:
```cpp
return mid;
```

## 9. Complexity Analysis

| Complexity | Value | Reason |
|---|---|---|
| Time | O(log n) | Search space is halved in each iteration. |
| Space | O(1) | Only a few variables are used. |

## 10. Quick Revision – Interview Recall

**Q1. Is the array sorted?**

The original array is sorted but rotated.

**Q2. How do we apply binary search?**

Identify the sorted half and check whether the target belongs to it.

**Q3. How do we identify the sorted half?**

Compare `nums[low]` with `nums[mid]`.

**Q4. What if the left half is sorted?**

Check whether the target lies between `nums[low]` and `nums[mid]`.

**Q5. What if the right half is sorted?**

Check whether the target lies between `nums[mid]` and `nums[high]`.

**Q6. What is the loop condition?**

`while(low <= high)`

**Q7. What if the target is not found?**

Return `-1`.

---

## Final Takeaway

**Search in Rotated Sorted Array = Modified Binary Search**

Remember this sequence:

1. Calculate `mid`.
2. Check whether `nums[mid] == target`.
3. Identify the sorted half.
4. Check whether the target belongs to that half.
5. Eliminate the other half.

**Pattern to remember:** Identify sorted half → Check target range → Eliminate half.