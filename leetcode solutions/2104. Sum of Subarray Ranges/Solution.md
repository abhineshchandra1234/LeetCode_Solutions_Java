# Intuition
<!-- Describe your first thoughts on how to solve this problem. -->
- we will generate all substrings using standard method
- for each substring we will find the min and max value
- using this min and max values, we will add the diff to res for each substring
- Finally return the res 

# Approach
<!-- Describe your approach to solving the problem. -->

# Complexity
- Time complexity: `O(n^2)`
<!-- Add your time complexity here, e.g. $$O(n)$$ -->

- Space complexity: `O(1)`
<!-- Add your space complexity here, e.g. $$O(n)$$ -->

# Code
```java []
class Solution {
    public long subArrayRanges(int[] nums) {
        int n = nums.length;
        long answer = 0;

        for (int left = 0; left < n; left++) {
            int minVal = nums[left], maxVal = nums[left];
            for (int right = left; right < n; right++) {
                minVal = Math.min(minVal, nums[right]);
                maxVal = Math.max(maxVal, nums[right]);
                answer += maxVal - minVal;
            }
        }

        return answer;
    }
}
```