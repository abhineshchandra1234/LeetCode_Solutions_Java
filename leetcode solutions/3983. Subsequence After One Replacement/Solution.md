# Intuition
<!-- Describe your first thoughts on how to solve this problem. -->
- we will build prefix and suffix arrays for substring s
- it will tell from start till curr index chars match with string t
- similarly for suffix it will tell from end till curr chars match with string t
- then we will traverse s substring indices and check if there is any char between r and l, if it is we will return true
- Otherwise we will return false at the end, if above all conditions fail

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
    public boolean canMakeSubsequence(String s, String t) {
        int n = s.length(), m = t.length();

        int[] pre = new int[n];
        int[] suff = new int[n];

        Arrays.fill(pre, -1);
        Arrays.fill(suff, -1);

        int j = 0;

        for (int i = 0; i < m && j < n; i++) {
            if (s.charAt(j) == t.charAt(i)) {
                pre[j] = i;
                j++;
            }
        }

        if (j == n) {
            return true;
        }

        j = n - 1;

        for (int i = m - 1; i >= 0 && j >= 0; i--) {
            if (s.charAt(j) == t.charAt(i)) {
                suff[j] = i;
                j--;
            }
        }

        for (int i = 0; i < n; i++) {
            boolean left = (i == 0 || pre[i - 1] != -1);
            boolean right = (i == n - 1 || suff[i + 1] != -1);

            if (left && right) {
                int l = (i == 0) ? -1 : pre[i - 1];
                int r = (i == n - 1) ? m : suff[i + 1];

                if (r - l > 1) {
                    return true;
                }
            }
        }

        return false;
    }
}
```