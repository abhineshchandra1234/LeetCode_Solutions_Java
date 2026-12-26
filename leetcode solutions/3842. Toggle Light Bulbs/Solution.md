# Intuition
<!-- Describe your first thoughts on how to solve this problem. -->
- we will solve this problem through simulation
- we will have array of size 101 with all false values
- then we will traverse bulbs, and invert bulb value in the array
- then we will traverse the array, if the value is true, we will add it to the res
- Finally return res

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
    public List<Integer> toggleLightBulbs(List<Integer> bulbs) {
        boolean[] on = new boolean[101];
        List<Integer> ans = new ArrayList();

        for (int bulb : bulbs) {
            on[bulb] = !on[bulb];
        }

        for (int i = 1; i <= 100; i++) {
            if (on[i])
                ans.add(i);
        }

        return ans;
    }
}
```