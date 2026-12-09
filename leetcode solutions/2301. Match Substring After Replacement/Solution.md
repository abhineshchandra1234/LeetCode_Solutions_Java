# Intuition
<!-- Describe your first thoughts on how to solve this problem. -->
- we will first store all the mappings using hashmap
- hashmap will have char and set of chars, one char can have multiple mappings
- then we will start traversing the array from 0 to m-n
- in each window of size n, we will compare the chars from string and sub string
- if both chars are not equal and map also doesnt contain mapping of second char, check for next window
- if both chars match we will return true
- Finally return false that is all windows are not suitable

# Approach
<!-- Describe your approach to solving the problem. -->

# Complexity
- Time complexity: `O(n^2)`
<!-- Add your time complexity here, e.g. $$O(n)$$ -->

- Space complexity: `O(n)`
<!-- Add your space complexity here, e.g. $$O(n)$$ -->

# Code
```java []
class Solution {
    public boolean matchReplacement(String s, String sub, char[][] mappings) {
        int m = s.length();
        int n = sub.length();

        Map<Character, Set<Character>> mp = new HashMap();

        for (char[] mapping : mappings) {
            char from = mapping[0];
            char to = mapping[1];

            mp.computeIfAbsent(from, k -> new HashSet()).add(to);
        }

        for (int i = 0; i <= m - n; i++) {
            boolean found = true;

            for (int j = 0; j < n; j++) {
                char c1 = sub.charAt(j);
                char c2 = s.charAt(i + j);

                if (c1 != c2 && !mp.getOrDefault(c1, Collections.emptySet()).contains(c2)) {
                    found = false;
                    break;
                }
            }

            if (found) {
                return true;
            }
        }

        return false;
    }
}
```