"""
Task 6: Kruskal's Minimum Spanning Tree (MST) using Union-Find
From: Greedy Graph Algorithms Lecture (Kruskal & Union-Find)
Tools: Python
"""

from typing import Dict, List, Tuple


class UnionFind:
    """Disjoint Set Union (DSU) with path compression and union by rank."""

    def __init__(self, vertices: List[str]):
        self.parent: Dict[str, str] = {v: v for v in vertices}
        self.rank: Dict[str, int] = {v: 0 for v in vertices}

    def find(self, node: str) -> str:
        """Find the root representative of the set containing `node`."""
        if self.parent[node] != node:
            self.parent[node] = self.find(self.parent[node])
        return self.parent[node]

    def union(self, u: str, v: str) -> bool:
        """
        Merge the sets containing `u` and `v`.
        Returns True if merged, or False if they are already in the same set (cycle).
        """
        root_u = self.find(u)
        root_v = self.find(v)

        if root_u == root_v:
            return False

        if self.rank[root_u] < self.rank[root_v]:
            self.parent[root_u] = root_v
        elif self.rank[root_u] > self.rank[root_v]:
            self.parent[root_v] = root_u
        else:
            self.parent[root_v] = root_u
            self.rank[root_u] += 1

        return True


def kruskal_mst(
    vertices: List[str],
    edges: List[Tuple[str, str, int]],
) -> Tuple[List[Tuple[str, str, int]], int]:
    """
    Compute the Minimum Spanning Tree (MST) using Kruskal's greedy algorithm.

    Greedy rule: Pick the lightest cable that does not create a cycle
    (find(u) != find(v)).

    Time Complexity:  O(E log E)
    Space Complexity: O(V + E)

    Returns:
        (mst_edges, total_mst_cost)
    """
    uf = UnionFind(vertices)
    sorted_edges = sorted(edges, key=lambda edge: edge[2])

    mst_edges: List[Tuple[str, str, int]] = []
    total_cost = 0

    for u, v, weight in sorted_edges:
        if uf.union(u, v):
            mst_edges.append((u, v, weight))
            total_cost += weight
            if len(mst_edges) == len(vertices) - 1:
                break

    return mst_edges, total_cost


if __name__ == "__main__":
    buildings = ["A", "B", "C", "D", "E", "F"]
    cables = [
        ("B", "C", 1),
        ("D", "E", 2),
        ("A", "C", 3),
        ("A", "B", 4),
        ("C", "D", 4),
        ("E", "F", 5),
        ("B", "E", 6),
        ("A", "D", 7),
        ("D", "F", 8),
    ]

    all_cables_cost = sum(weight for _, _, weight in cables)
    mst_edges, mst_cost = kruskal_mst(buildings, cables)
    saved_pct = ((all_cables_cost - mst_cost) / all_cables_cost) * 100

    print("=== Kruskal's MST (6 Buildings Network) ===")
    print(f"All cables total cost : {all_cables_cost}")
    print(f"MST total cost        : {mst_cost}")
    print(f"Cable cost saved      : {saved_pct:.1f}%")
    print("\nSelected MST cables:")
    for u, v, weight in mst_edges:
        print(f"  {u} -- {v} (cost: {weight})")
