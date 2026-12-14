# Intuition
<!-- Describe your first thoughts on how to solve this problem. -->
- we can calculate total count of reversed pyramid, then we can reverse the grid and find reversed pyramid again for upright pyramid
- for each cell we will store the max height of pyramid possible at that very cell
- each cell height will be equal to the min of below left, below right and just below cell + 1
- we will add all these values to ans for both reversed pyramids
- finally return res

# Approach
<!-- Describe your approach to solving the problem. -->

# Complexity
- Time complexity: `O(m*n)`
<!-- Add your time complexity here, e.g. $$O(n)$$ -->

- Space complexity: `O(m*n)`
<!-- Add your space complexity here, e.g. $$O(n)$$ -->

# Code
```java []
class Solution {

    public int countPyramids(int[][] grid) {
        int m = grid.length,
                n = grid[0].length;
        int[][] f = new int[m][n];
        int ans = 0;

        // Upright pyramids
        for (int i = m - 1; i >= 0; --i) {
            for (int j = 0; j < n; ++j) {
                if (grid[i][j] == 0) {
                    f[i][j] = -1;
                } else if (i == m - 1 || j == 0 || j == n - 1) {
                    f[i][j] = 0;
                } else {
                    f[i][j] = Math.min(
                            Math.min(f[i + 1][j - 1], f[i + 1][j]),
                            f[i + 1][j + 1]) + 1;
                    ans += f[i][j];
                }
            }
        }

        // Inverse pyramids
        for (int i = 0; i < m; ++i) {
            for (int j = 0; j < n; ++j) {
                if (grid[i][j] == 0) {
                    f[i][j] = -1;
                } else if (i == 0 || j == 0 || j == n - 1) {
                    f[i][j] = 0;
                } else {
                    f[i][j] = Math.min(
                            Math.min(f[i - 1][j - 1], f[i - 1][j]),
                            f[i - 1][j + 1]) + 1;
                    ans += f[i][j];
                }
            }
        }

        return ans;
    }
}
```