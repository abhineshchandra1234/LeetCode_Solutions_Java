# Intuition
<!-- Describe your first thoughts on how to solve this problem. -->
- we can solve this problem using stack
- we will compare curr char with top char of stack
- if the diff is 1 or 25 (reverse), then we will pop char from stack
- otherwise we will add curr char to the stack
- finally return stack as the string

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
    public String resultingString(String s) {
        StringBuilder st = new StringBuilder();

        for (char ch : s.toCharArray()) {
            if (st.length() > 0) {
                int diff = Math.abs(st.charAt(st.length() - 1) - ch);
                if (diff == 1 || diff == 25) {
                    st.deleteCharAt(st.length() - 1);
                    continue;
                }
            }

            st.append(ch);
        }

        return st.toString();
    }
}
```