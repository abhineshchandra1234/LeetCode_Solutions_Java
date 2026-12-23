# Intuition
<!-- Describe your first thoughts on how to solve this problem. -->
- any character will be part of its left elements and right elements
- so no of substring is equal to `left * right`
- for unique nos `left = i+1 right = n-i`
- for duplicate nos `left = i - last(char)`
- everything else remains the same
- for this type of questions where char is part of substring do `left * right`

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
    public long appealSum(String s) {
        int n = s.length();
        int[] last = new int[26];
        Arrays.fill(last, -1);

        long res = 0;

        for (int i = 0; i < n; i++) {
            int ch = s.charAt(i) - 'a';

            long leftS = i - last[ch];
            long rightE = n - i;

            res += leftS * rightE;

            last[ch] = i;
        }

        return res;
    }
}
```