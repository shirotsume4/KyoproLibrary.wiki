# Matrix（行列計算）

mod 998244353 とかでやるタイプの行列計算をサポートします。以下では、各計算は mod 998244353 （または各自で設定した素数）であると想定してください。整数や小数の範囲で済む場合は numpy を使ってください。

## コンストラクタ

> A = Matrix(r, c, mod = 998244353)

r × c の零行列を作ります。mod は自由に決めることができますが、mod は素数で、行列の各要素が 0 以上 mod 未満である必要があります。
また、演算の際は各行列の mod が共通である必要があります。

## makeone

> A = Matrix.makeone(r)

r × r 単位行列を作ります。

## 添え字

> x = A[i, j]

i行j列の要素を取得します。

> A[i, j] += x

このようにもできます。

## add, sub, mul

> C = A + B

> D = A - B

> E = A * B

2 つの行列 A, B に対し、行列の演算 A + B, A - B, A * B が行えます。これが定義されていないならassertエラーとなります。

## augment

> C = A.augment(B)

行列 A, B の拡大行列 (A|B) を返します。

## diminish

> C = A.diminish(c)

行列 A の先頭 c 列のみからなる行列を返します。

## hakidashi

> B = A.hakidashi()

行列 A に対しガウスの消去法を行います。連立方程式を解くときや逆行列を求める際に使います。

## inv

>flag, B = A.inv()

正方行列 A の逆行列を求めます。返り値は 2 つあり、 1 つめは逆行列が存在するかどうかのフラグ（存在するなら 1 、しないなら0）、 2 つめは逆行列です。（flag = 0 の場合零行列が返ります）

そもそも A が逆行列でないときはエラーとなります。

## lineareq

> ans, B = A.lineareq(b)

線形方程式 Ax = b を解きます。ここで、 ある正整数 n, m が存在し、 A が n × m 行列、 b が n × 1 行列（ベクトル）である必要があります。
解がないとき None, None が返ります。解が存在するとき、 ans, B が返ります。ans は解のひとつ、 B は基底ベクトルです。

## rank

> a = rank(A)

A の rank です。

## det

> x = A.det()

正方行列 A の行列式を求めます。

## print

> A.print()

A の各要素を、行ごとに改行区切り、各行の要素ごとに空白区切りで出力します。

# verify
全部 Library Checker です。

[Determinant of Matrix](https://judge.yosupo.jp/problem/matrix_det) : https://judge.yosupo.jp/submission/87800

[System of Linear Equations](https://judge.yosupo.jp/problem/system_of_linear_equations) : https://judge.yosupo.jp/submission/87798

[Inverse Matrix](https://judge.yosupo.jp/problem/inverse_matrix) : https://judge.yosupo.jp/submission/87799

