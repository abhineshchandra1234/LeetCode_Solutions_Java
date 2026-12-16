# Intuition
<!-- Describe your first thoughts on how to solve this problem. -->
- we can traverse through the nums array and the max len of non decreasing subarray
- we can add 1 to the max len as we change max one element
- next task is to be find max len by merging two subarrays
- we can change no to the left of curr if `nums[i - 2] <= nums[i]`
- we can change curr no if `nums[i - 1] <= nums[i + 1]`
- if any of the two merge conditions is correct, we can find the new length by adding prev sub array length to curr length
- Finally return res after all the above operations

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
    public int longestSubarray(int[] nums) {
        int n = nums.length;

        int prevLen = 0;
        int i = 0;

        int res = 1;

        while (i < n) {
            int j = i;
            while (j + 1 < n && nums[j] <= nums[j + 1]) {
                j++;
            }
            int len = j - i + 1;

            res = Math.max(res, Math.min(len + 1, n));

            if (i >= 2) {
                boolean changeL = (nums[i - 2] <= nums[i]);
                boolean changeCurr = (i + 1 < n) && (nums[i - 1] <= nums[i + 1]);

                if (changeL || changeCurr) {
                    res = Math.max(res, prevLen + len);
                }
            }
            prevLen = len;
            i = j + 1;
        }

        return res;
    }
}
```