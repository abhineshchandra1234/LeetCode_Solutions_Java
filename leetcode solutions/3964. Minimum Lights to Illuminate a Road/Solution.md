# Intuition
<!-- Describe your first thoughts on how to solve this problem. -->
- we will solve it using difference array technique
- there will be a diff array which will record how many light bulbs are on in a range
- Instead of going sequentially and recording each bulb will take `n^2` time 

# Approach
<!-- Describe your approach to solving the problem. -->
- we will traverse lights array and update left and right raange for each lighted bulb
- then we will traverse diff array and update cumalative sum
- if cumalative sum is zero, we will light bulb at i+1 as it will cover both prev and next position and we will increase res count too
- Finally return res at the end

# Complexity
- Time complexity: `O(n)`
<!-- Add your time complexity here, e.g. $$O(n)$$ -->

- Space complexity: `O(n)`
<!-- Add your space complexity here, e.g. $$O(n)$$ -->

# Code
```java []
class Solution {
    public int minLights(int[] lights) {
        int n = lights.length;

        int[] diff = new int[n];

        for (int i = 0; i < n; i++) {
            if (lights[i] > 0) {
                int l = Math.max(0, i - lights[i]);
                int r = Math.min(n - 1, i + lights[i]);

                diff[l] += 1;
                if (r + 1 < n)
                    diff[r + 1] -= 1;
            }
        }

        int cumS = 0;
        int res = 0;

        for (int i = 0; i < n; i++) {
            cumS += diff[i];

            if (cumS == 0) {
                res++;
                cumS += 1;
                int r = Math.min(n - 1, i + 2);
                if (r + 1 < n)
                    diff[r + 1] -= 1;
            }
        }

        return res;
    }
}
```