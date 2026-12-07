# Intuition
<!-- Describe your first thoughts on how to solve this problem. -->
- we will solve this problem through greedy approach
- we will traverse all indices
- if i+1 is empty, we will add food to count and increase index by 3 as two hamsters can eat the same food
- if i-1 is empty, we will add food to count and move to next index
- if above both conditions fails, we will return -1, as one of the hamsters cannot eat food
- lastly if the curr index is empty we will move to next index
- finally return res   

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
    public int minimumBuckets(String hamsters) {
        int n = hamsters.length();

        int res = 0;
        int i = 0;

        while (i < n) {
            if (hamsters.charAt(i) == 'H') {
                if (i + 1 < n && hamsters.charAt(i + 1) == '.') {
                    res++;
                    i += 3;
                } else if (i - 1 >= 0 && hamsters.charAt(i - 1) == '.') {
                    res++;
                    i++;
                } else {
                    return -1;
                }
            } else {
                i++;
            }
        }

        return res;
    }
}
```