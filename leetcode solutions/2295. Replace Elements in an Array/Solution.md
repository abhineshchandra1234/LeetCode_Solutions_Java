# Intuition
<!-- Describe your first thoughts on how to solve this problem. -->
- we will use hashmap to solve this. first we will store value and index in map. 
- Then we will parse operations. we will do operations on that particular index. 
- then update the same in map. map helps to access value at particular index faster.

# Approach
<!-- Describe your approach to solving the problem. -->

# Complexity
- Time complexity: `O(n)`
<!-- Add your time complexity here, e.g. $$O(n)$$ -->

- Space complexity: `O(n)`
<!-- Add your space complexity here, e.g. $$O(n)$$ -->

# Code
```java []
class Solution {
    public int[] arrayChange(int[] nums, int[][] operations) {
        HashMap<Integer, Integer> mp = new HashMap();

        for (int i = 0; i < nums.length; i++) {
            mp.put(nums[i], i);
        }

        for (int i = 0; i < operations.length; i++) {
            int j = mp.get(operations[i][0]);
            nums[j] = operations[i][1];
            mp.put(nums[j], j);
        }

        return nums;
    }
}
```