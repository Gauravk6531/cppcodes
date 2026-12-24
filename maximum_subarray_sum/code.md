# Maximum Sub Array Sum

## **Approach 1: Brute Force**

Generate all possible contiguous subarrays and calculate their sums.

```
#include <iostream>
#include <climits>
using namespace std;

int main() {
    int arr[] = {-2, 1, -3, 4, -1, 2, 1, -5, 4};
    int n = 9;

    int maxSum = INT_MIN;

    for(int i = 0; i < n; i++) {
        int sum = 0;

        for(int j = i; j < n; j++) {
            sum += arr[j];
            maxSum = max(maxSum, sum);
        }
    }

    cout << maxSum;

    return 0;
}
```

**Complexity:**

- Time: $O(n^2)$
- Space: $O(1)$

We can optimize this further using Kadane's Algorithm.

## **Approach 2: Kadane's Algorithm (Optimal)**

Optimal – $O(n)$

**Core concept:**

At every element, we have two choices:

1. Extend the previous subarray by adding the current element.
2. Start a new subarray from the current element.

We choose whichever gives the larger sum.

The formula is:

$$
\text{currentSum} = \max(\text{arr}[i], \text{currentSum} + \text{arr}[i])
$$

$$
\text{maxSum} = \max(\text{maxSum}, \text{currentSum})
$$

### **C++ Code**

```
#include <iostream>
#include <algorithm>
#include <climits>
using namespace std;

int main() {

    int arr[] = {-2, 1, -3, 4, -1, 2, 1, -5, 4};
    int n = 9;

    int currentSum = 0;
    int maxSum = INT_MIN;

    for(int i = 0; i < n; i++) {

        currentSum = max(arr[i], currentSum + arr[i]);

        maxSum = max(maxSum, currentSum);
    }

    cout << "Maximum Subarray Sum: " << maxSum;

    return 0;
}
```
## **Complexity Analysis**

| Complexity | Value |
| --- | --- |
| Time | $O(n)$ |
| Space | $O(1)$ |