# 補題集

## 1. 問題の定式化

### 定義 1.1：最大三角形数

平面上に $`n`$ 本の直線を配置する。その直線を辺としてできる三角形のうち、内部が互いに重ならないものの最大個数を $`K(n)`$ とする。

### 定義 1.2：配置条件

三角形の3辺は配置した直線上の線分であり、数える三角形の内部は互いに重ならないものとする。平行線や3本以上の直線が一点で交わる配置を許すかどうかは、採用する問題設定に従う。

## 2. 既知の上界

### 補題 2.1：田村の上界

**定義域・仮定**

$`n`$ は整数であり、

```math
n\geq3
```

とする。

**結論**

```math
\boxed{
K(n)\leq
\left\lfloor\frac{n(n-2)}{3}\right\rfloor
}
```

証明は別文書「[既知上界の証明](Proofs.md)」の補題 2.1 に記載する。

### 補題 2.2：Clément–Bader の改良上界（2007）

**定義域・仮定**

$`n`$ は整数であり、

```math
n\geq3
```

とする。

**結論**

```math
\boxed{
K(n)\leq
\left\lfloor\frac{n(n-2)}{3}\right\rfloor
-
\mathbf{1}_{\{n\bmod6\in\{0,2\}\}}
}
```

ここで $`\mathbf{1}_{A}`$ は、条件 $`A`$ が成立するとき1、成立しないとき0となる指示関数である。したがって、$`n\equiv0,2\pmod6`$ のとき田村の上界より1小さく、それ以外では田村の上界と一致する。

証明は別文書「[既知上界の証明](Proofs.md)」の補題 2.2 に記載する。

## 3. 最適性が証明されている無限系列

### 定理 3.1：直線本数の無限系列における最大三角形数

**定義域・仮定**

\(t\) は非負整数とする。\(n\) 本の直線で作る互いに重ならない三角形の最大個数を \(K(n)\) とする。

**結論**

次の4系列では、構成による下界と一般上界が一致し、最大三角形数が確定している。

1. \(n=2\cdot2^t+1\) のとき

   ```math
   \boxed{K(n)=\frac{n(n-2)}{3}}
   ```

2. \(n=6\cdot2^t+1\) のとき

   ```math
   \boxed{K(n)=\frac{n(n-2)-2}{3}}
   ```

3. \(n=14\cdot2^t+1\) のとき

   ```math
   \boxed{K(n)=\frac{n(n-2)}{3}}
   ```

4. \(n=18\cdot2^t+1\) のとき

   ```math
   \boxed{K(n)=\frac{n(n-2)-2}{3}}
   ```

ここでいう「確定」は、単に右辺の個数を実現する配置が知られているという意味ではない。各系列のすべての \(t\geq0\) について、実現配置が一般上界

```math
K(n)\leq\left\lfloor\frac{n(n-2)}{3}\right\rfloor
```

に達するため、右辺が最大値であることを意味する。

**証明の根拠**

- 最初の3系列は、Forge–Ramírez Alfonsín および Bartholdi–Blanc–Loisel による反復的な配置構成に基づく。初期配置から直線本数を \(n\mapsto2n-1\) とする反復操作を行い、各段階で上界に達する配置を得る。
- 第4系列は Parpalak–Utkin (2026) による。19本の直線による初期配置が反復構成の条件を満たすことを、計算機支援の区間検証および組合せ論的検証で確認し、同じ反復操作によって \(n=18\cdot2^t+1\) の全段階で上界に達することを示した。

**証明文書・原典への対応**

- Bartholdi, Blanc, Loisel, [On Simple Arrangements of Lines and Pseudo-Lines in P² and R² with the Maximum Number of Triangles](https://arxiv.org/abs/0706.0723) (2007).
- Parpalak and Utkin, [The 18·2ᵗ+1 Triangle-Maximal Series of Straight Lines](https://arxiv.org/abs/2604.22035) (2026).
- 系列と最大値の一覧：[Wolfram MathWorld – Kobon Triangle](https://mathworld.wolfram.com/KobonTriangle.html)。

**注意**

\(3\cdot2^t+1\) は独立した第5の系列ではない。\(t\geq1\) では

```math
3\cdot2^t+1=6\cdot2^{t-1}+1
```

となり、第2系列の一部と重複する。\(t=0\) の \(n=4\) は別途 \(K(4)=2\) として確定している。

また、Parpalak–Utkin (2026) が構成した \(n=6\cdot2^t+2\) の系列は、Blanc の単純配置上界を超える配置の系列であり、ここに列挙した「最大値が確定した系列」とは区別する。
