# Intuition
<!-- Describe your first thoughts on how to solve this problem. -->
- we will calculate the indegree and outdegree of every node and create a adjancy list
- we will track of the selected node using bitmask
- current position in the ordering is calculated using `Integer.bitCount(mask) + 1`
- we will select an unvisited node, whose indegree is 0
- we will temporarly decrease the indegree of children, to make them eligible for selection
- we will calculate profit using `score[i] * pos`
- we will restore the indegree of childrens and use mask to avoid recalculation of states

# Approach
<!-- Describe your approach to solving the problem. -->

# Complexity
- Time complexity: `O(2^n)`
<!-- Add your time complexity here, e.g. $$O(n)$$ -->

- Space complexity: `O(2^n)`
<!-- Add your space complexity here, e.g. $$O(n)$$ -->

# Code
```java []
class Solution {
    private int[] memo = new int[1 << 22];

    public int maxProfit(int n, int[][] edges, int[] score) {
        int[] outD = new int[n];
        int[] inD = new int[n];

        for (int[] edge : edges) {
            outD[edge[0]]++;
            inD[edge[1]]++;
        }

        int[][] adj = new int[n][];
        for (int i = 0; i < n; i++) {
            adj[i] = new int[outD[i]];
        }

        int[] fill = new int[n];
        for (int[] edge : edges) {
            int u = edge[0];
            int v = edge[1];
            adj[u][fill[u]++] = v;
        }

        Arrays.fill(memo, -1);

        return solve(0, n, inD, adj, score);
    }

    private int solve(int mask, int n, int[] inD, int[][] adj, int[] score) {
        if (mask == (1 << n) - 1)
            return 0;
        if (memo[mask] != -1)
            return memo[mask];

        int pos = Integer.bitCount(mask) + 1;
        int best = 0;

        for (int i = 0; i < n; i++) {
            if ((mask & (1 << i)) != 0)
                continue;

            if (inD[i] != 0)
                continue;

            int[] children = adj[i];

            for (int child : children) {
                inD[child]--;
            }

            best = Math.max(best, score[i] * pos + solve(mask | (1 << i), n, inD, adj, score));

            for (int child : children) {
                inD[child]++;
            }
        }
        return memo[mask] = best;
    }
}
```