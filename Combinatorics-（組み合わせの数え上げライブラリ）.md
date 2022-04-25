# Combinatorics
組み合わせのライブラリです。入力の最大値を maxi とすると対し前計算が Θ(maxi) かかります。デフォルトでは maxi = 3 × 10^6 となっています。

## コンストラクタ

>hoge = Combinatorics(MOD)

MOD はあらかじめ決められた <strong>素数</strong> です。



## choose
>def choose(self, n, k) -> int:\
>hoge.choose(n, k)

n_C_k % MOD を返します。

### 制約
-10^18 <= n < maxi\
-10^18 <= k < maxi

## perm
>def perm(self, n, k) -> int:\
>hoge.perm(n, k)

n_P_k % MOD を返します。

### 制約
-10^18 <= n < maxi\
-10^18 <= k < maxi

## homop
>def homop(self, n, k) -> int:\
>hoge.homop(n, k)

n_H_k % MOD を返します。 homop(0, 0) = 1 としています。

### 制約
-10^18 <= n < maxi\
-10^18 <= k < maxi

-10^18 <= n + k - 1 < maxi

## factorial
> hoge.factorial(n)

 n! % MOD を返します。 0! = 1 です。

### 制約

$ 0 <= n <= maxi$

## 備考
負の値が入力された際は、単に0が返ってきます。（負の二項係数には対応していません）

計算量は、構築 Θ (maxi) 、 クエリ O(1) です。

## verified with:
https://yukicoder.me/submissions/755756

https://atcoder.jp/contests/agc054/submissions/31164591 (TL が厳しいので、maxiの調整と入力の高速化が必要)
