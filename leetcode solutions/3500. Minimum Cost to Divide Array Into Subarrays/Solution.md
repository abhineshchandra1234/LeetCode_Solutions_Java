# Intuition
<!-- Describe your first thoughts on how to solve this problem. -->
- Start from index l and try making a partition ending at every possible index r.
- For each partition, calculate its cost using prefix sums in O(1).
- Once a partition is selected, recursively calculate the minimum cost for the remaining elements.
- Try all possible partitions and take the minimum.
- Use memoization to avoid solving the same starting index repeatedly.

# Approach
<!-- Describe your approach to solving the problem. -->

# Complexity
- Time complexity: `O(n^2)`
<!-- Add your time complexity here, e.g. $$O(n)$$ -->

- Space complexity: `O(n)`
<!-- Add your space complexity here, e.g. $$O(n)$$ -->

# Code
```java []
class Solution {

    int n;
    long[] memo = new long[1001];

    public long minimumCost(int[] nums, int[] cost, int k) {
        n = nums.length;

        long[] pNums = new long[n];
        long[] pCost = new long[n];

        pNums[0] = nums[0];
        pCost[0] = cost[0];

        for (int i = 1; i < n; i++) {
            pNums[i] = pNums[i - 1] + nums[i];
            pCost[i] = pCost[i - 1] + cost[i];
        }

        Arrays.fill(memo, -1);
        return solve(0, k, pNums, pCost);
    }

    private long solve(int l, int k, long[] pNums, long[] pCost) {
        if (l == n)
            return 0;

        if (memo[l] != -1)
            return memo[l];

        long best = Long.MAX_VALUE;

        long costBeforeStart = (l > 0) ? pCost[l - 1] : 0;
        long remainingCostSum = pCost[n - 1] - costBeforeStart;

        for (int r = l; r < n; r++) {
            long subarrayCostSum = pCost[r] - costBeforeStart;
            long currSubArrayCost = (pNums[r] * subarrayCostSum) + (k * remainingCostSum);
            best = Math.min(best, currSubArrayCost + solve(r + 1, k, pNums, pCost));
        }
        return memo[l] = best;
    }
}
```