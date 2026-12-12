# Intuition
<!-- Describe your first thoughts on how to solve this problem. -->
- we will traverse nums and take absolute value of each no
- we will find max1 and max2 numbers
- then we will simply multiply max1 and max2 with 10^5 and return it as the result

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
    public long maxProduct(int[] nums) {
        long mx = 0;
        long mx2 = 0;

        for (int x : nums) {
            long v = Math.abs((long) x);
            if (v > mx) {
                mx2 = mx;
                mx = v;
            } else if (v > mx2) {
                mx2 = v;
            }
        }

        return mx * mx2 * (long) 1e5;
    }
}
```