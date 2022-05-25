# EulerTour_and_LCA

与えられた木上で、2点のLCA(Lowest Common Ancestor) を高速に求めることができます。

その過程で、オイラーツアーによる行きがけ帰りがけ順の取得を非再帰で行っています。

また、LCAを求める過程でセグメント木を用いています。これはACL for Python の実装をもとにして、一部今回不要な部分を削除しています。

## 入力の形式

> graph = [[] for _ in range(n)]

として、graph[i]が頂点iと隣接する頂点番号のリストになるようにしてください。たとえば(u,v) 間に辺を張るときは

> graph[u].append(v); graph[v].append(u) 

としてください。
以降ではこれが表すグラフは無向木であるものとします。

## EulerTour

> ET = EulerTour(s, graph)

始点を頂点sとしたときのgraphのオイラーツアーを返します。

すなわち、[[ABC213D | https://atcoder.jp/contests/abc213/tasks/abc213_d]] の答え（を0-indexedにしたもの）がlistで返されます。

## CalcDepth

> depth = CalcDepth(s, graph)

各頂点の深さを求めます。すなわち、
depth[i] = （頂点sから辺をたどって頂点iにたどり着くまでに通る辺の個数の最小値）を各iについて求めます。

## LCA のコンストラクタ

> L = LCA(graph)

graphの（根を0とする）LCAを求めるための下準備をします。

### L.lca()

> a = L.lca(u, v)

頂点u, vのLCAを返します。

### L.dist()

> d = L.dist(u, v)

頂点uから頂点vまでの距離を求めます。


