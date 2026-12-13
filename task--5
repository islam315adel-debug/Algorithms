"""
Task 5: Bipartite Checker (Team Conflict Splitter using BFS Coloring)
From: Graph Lecture - Mini Project Ideas (Beginner)
Tools: Python
"""

from collections import deque
from typing import Dict, List, Optional, Tuple


def split_into_teams(
    people: List[str],
    conflicts: List[Tuple[str, str]],
) -> Tuple[bool, Optional[List[str]], Optional[List[str]], str]:
    """
    Split people into two teams (Team A and Team B) so that no two people
    with a conflict are placed in the same team, using BFS 2-coloring.

    Time Complexity:  O(V + E)
    Space Complexity: O(V + E)

    Returns:
        (is_bipartite, team_a, team_b, message)
    """
    # Build undirected adjacency list for conflict pairs
    graph: Dict[str, List[str]] = {person: [] for person in people}
    for u, v in conflicts:
        if u not in graph:
            graph[u] = []
        if v not in graph:
            graph[v] = []
        if u == v:
            return False, None, None, f"Self-conflict detected for '{u}'."
        graph[u].append(v)
        graph[v].append(u)

    # color[person] = 0 (Team A) or 1 (Team B); unvisited if not in dict
    color: Dict[str, int] = {}

    for start in graph:
        if start in color:
            continue

        color[start] = 0
        queue = deque([start])

        while queue:
            curr = queue.popleft()
            for neighbor in graph[curr]:
                if neighbor not in color:
                    color[neighbor] = 1 - color[curr]
                    queue.append(neighbor)
                elif color[neighbor] == color[curr]:
                    return (
                        False,
                        None,
                        None,
                        f"Cannot split into 2 teams: conflict cycle found between '{curr}' and '{neighbor}'.",
                    )

    team_a = [p for p in graph if color[p] == 0]
    team_b = [p for p in graph if color[p] == 1]
    return True, team_a, team_b, "Successfully split into two conflict-free teams."


if __name__ == "__main__":
    print("=== Example 1: Valid Two-Team Split ===")
    people_1 = ["Ali", "Sara", "Omar", "Mona", "Youssef", "Nour"]
    conflicts_1 = [
        ("Ali", "Sara"),
        ("Sara", "Omar"),
        ("Omar", "Mona"),
        ("Youssef", "Nour"),
    ]
    ok, team_a, team_b, msg = split_into_teams(people_1, conflicts_1)
    print(f"Result: {msg}")
    if ok:
        print(f"Team A: {team_a}")
        print(f"Team B: {team_b}")

    print("\n=== Example 2: Odd Cycle Conflict (Impossible) ===")
    people_2 = ["Ahmed", "Karim", "Hassan"]
    conflicts_2 = [
        ("Ahmed", "Karim"),
        ("Karim", "Hassan"),
        ("Hassan", "Ahmed"),
    ]
    ok, team_a, team_b, msg = split_into_teams(people_2, conflicts_2)
    print(f"Result: {msg}")
