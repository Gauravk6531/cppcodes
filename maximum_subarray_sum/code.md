Approach 2: Kadane's Algorithm (Optimal)
Optimal – O(n)
Core concept:

At every element, we have two choices:
1. Extend the previous subarray by adding the current element.
2. Start a new subarray from the current element.
We choose whichever gives the larger sum.

The formula is:
\[
currentSum = \max(arr[i], currentSum + arr[i])
\]

\[
maxSum = \max(maxSum, currentSum)
\]

C++ Code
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