# Intuition
<!-- Describe your first thoughts on how to solve this problem. -->
- First we will find the total sum
- then we will traverse through the index
- we will calculate left sum by adding curr
- we will calculate right sum by subtracting left sum from total
- then we will count left nos by curr + 1
- then we will count right nos by total - left count
- then we will find left avg and right avg by dividing sum by count of nos
- then we will find diff by taking absolute value of difference of left and right avg
- if diff is less than res update res and store curr index
- finally return curr index

# Approach
<!-- Describe your approach to solving the problem. -->

# Complexity
- Time complexity: `O(n)`
<!-- Add your time complexity here, e.g. $$O(n)$$ -->

- Space complexity: `O(1)`
<!-- Add your space complexity here, e.g. $$O(n)$$ -->

# Code
```java []
class Solution {
    public int minimumAverageDifference(int[] nums) {
        int n = nums.length;

        long sum = 0;
        for (int i = 0; i < n; i++) {
            sum += nums[i];
        }

        long ls = 0;
        long rs = 0;

        int res = Integer.MAX_VALUE;
        int idx = -1;

        for (int i = 0; i < n; i++) {
            ls += nums[i];
            rs = sum - ls;

            int n1 = i + 1;
            int n2 = n - n1;

            long lavg = ls / n1;
            long ravg = (i == n - 1) ? 0 : rs / n2;

            int diff = (int) Math.abs(lavg - ravg);

            if (res > diff) {
                res = diff;
                idx = i;
            }
        }

        return idx;
    }
}
```