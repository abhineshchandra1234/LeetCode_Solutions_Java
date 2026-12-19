# Intuition
<!-- Describe your first thoughts on how to solve this problem. -->
- we will traverse words sequentially and compare chars from words and s
- if any char doesnt match return false, otherwise move to next char
- if we have reached end of s, return true
- if above conditions fails return false, which means s still have chars left 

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
    public boolean isPrefixString(String s, String[] words) {
        int i = 0;
        int n = s.length();

        for (String word : words) {
            for (int j = 0; j < word.length(); j++) {
                if (i < n && word.charAt(j) == s.charAt(i))
                    i++;
                else
                    return false;
            }
            if (i == n)
                return true;
        }
        return false;
    }
}
```