# EulerTour_and_LCA

与えられた木上で、2点のLCA(Lowest Common Ancestor) を高速に求めることができます。

その過程で、オイラーツアーによる行きがけ帰りがけ順の取得を非再帰で行っています。

## 入力の形式

> graph = [[] for _ in range(n)]

として、graph[i]が頂点iと隣接する頂点番号のリストになるようにしてください。たとえば(u,v) 間に辺を張るときは

> graph[u].append(v); graph[v].append(u) 

としてください。
以降ではこれが表すグラフは無向木であるものとします。

## EulerTour

> ET = EulerTour(s, graph)

始点を頂点sとしたときのgraphのオイラーツアーを返します。

すなわち、[[ABC213D | https://atcoder.jp/contests/abc213/tasks/abc213_d]]

## CalcDepth

> depth = CalcDepth(s, graph)
