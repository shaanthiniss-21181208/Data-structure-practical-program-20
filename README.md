class Solution:
    def dfsOfGraph(self, adj):
        
        V = len(adj)
        visited = [False] * V
        result = []
        
        def dfs(node):
            visited[node] = True
            result.append(node)
            
            for neighbor in adj[node]:
                if not visited[neighbor]:
                    dfs(neighbor)
        
        dfs(0)
        
        return result# Data-structure-practical-program-20
