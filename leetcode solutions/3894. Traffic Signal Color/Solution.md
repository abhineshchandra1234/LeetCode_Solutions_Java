# Intuition
<!-- Describe your first thoughts on how to solve this problem. -->
- we will use simulation to solve this
- we will start from min value and its state and then move to large values and its state

# Approach
<!-- Describe your approach to solving the problem. -->

# Complexity
- Time complexity: `O(1)`
<!-- Add your time complexity here, e.g. $$O(n)$$ -->

- Space complexity: `O(1)`
<!-- Add your space complexity here, e.g. $$O(n)$$ -->

# Code
```java []
class Solution {
    public String trafficSignal(int timer) {
        if (timer == 0)
            return "Green";

        if (timer == 30)
            return "Orange";

        if (timer > 30 && timer <= 90)
            return "Red";

        return "Invalid";
    }
}
```