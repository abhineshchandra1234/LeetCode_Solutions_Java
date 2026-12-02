# Intuition
<!-- Describe your first thoughts on how to solve this problem. -->
- first we will initialize dsu, every index will belong to its own group
- for every pair we will merge their group using union
- we will group all indices having same parent using the map
- for every group we will collect all chars, then we will sort them in ascending order
- then we will put the sorted chars back into original indices
- finally return the res

# Approach
<!-- Describe your approach to solving the problem. -->

# Complexity
- Time complexity: `O(nlogn)`
<!-- Add your time complexity here, e.g. $$O(n)$$ -->

- Space complexity: `O(n)`
<!-- Add your space complexity here, e.g. $$O(n)$$ -->

# Code
```java []
class Solution {
    int[] parent;
    int[] rank;

    int find(int x) {
        if (x == parent[x])
            return x;

        return parent[x] = find(parent[x]);
    }

    void Union(int x, int y) {
        int x_parent = find(x);
        int y_parent = find(y);

        if (x_parent == y_parent)
            return;

        if (rank[x_parent] > rank[y_parent]) {
            parent[y_parent] = x_parent;
        } else if (rank[x_parent] < rank[y_parent]) {
            parent[x_parent] = y_parent;
        } else {
            parent[x_parent] = y_parent;
            rank[y_parent]++;
        }
    }

    public String smallestStringWithSwaps(String s, List<List<Integer>> pairs) {
        int n = s.length();

        parent = new int[n];
        rank = new int[n];
        for (int i = 0; i < n; i++) {
            parent[i] = i;
        }

        for (List<Integer> p : pairs) {
            Union(p.get(0), p.get(1));
        }

        Map<Integer, List<Integer>> mp = new HashMap();
        for (int i = 0; i < n; i++) {
            mp.computeIfAbsent(find(i), k -> new ArrayList()).add(i);
        }

        char[] res = s.toCharArray();
        for (List<Integer> indices : mp.values()) {
            char[] chars = new char[indices.size()];
            for (int k = 0; k < indices.size(); k++) {
                chars[k] = s.charAt(indices.get(k));
            }
            Arrays.sort(chars);
            for (int k = 0; k < indices.size(); k++) {
                res[indices.get(k)] = chars[k];
            }
        }
        return new String(res);
    }
}
```