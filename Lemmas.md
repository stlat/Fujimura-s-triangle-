# 補題集

## 1. 問題の定式化

### 定義 1.1：最大三角形数

平面上に $`n`$ 本の直線を配置する。その直線を辺としてできる三角形のうち、内部が互いに重ならないものの最大個数を $`K(n)`$ とする。

### 定義 1.2：配置条件

三角形の3辺は配置した直線上の線分であり、数える三角形の内部は互いに重ならないものとする。平行線や3本以上の直線が一点で交わる配置を許すかどうかは、採用する問題設定に従う。

## 2. 既知の上界

### 補題 2.1：田村の上界

$`n\geq3`$ において、

```math
K(n)\leq\left\lfloor\frac{n(n-2)}{3}\right\rfloor
```

証明は別文書「[既知上界の証明](Proofs.md)」の補題 2.1 を参照。

### 補題 2.2：Clément–Bader の改良上界（2007）

$`n\geq3`$ において、

```math
K(n)\leq\left\lfloor\frac{n(n-2)}{3}\right\rfloor-\mathbf{1}_{\{n\bmod6\in\{0,2\}\}}
```

ここで $`\mathbf{1}_{A}`$ は、条件 $`A`$ が成立するとき1、成立しないとき0となる指示関数である。

証明は別文書「[既知上界の証明](Proofs.md)」の補題 2.2 を参照。

## 3. 最適性が証明されている無限系列

### 定理 3.1：最大三角形数が確定している直線本数の系列

次の4系列では、構成による下界と上界が一致する。

1. $`n=2\cdot2^t+1`$ のとき

   ```math
   \boxed{K(n)=\frac{n(n-2)}{3}}
   ```

2. $`n=6\cdot2^t+1`$ のとき

   ```math
   \boxed{K(n)=\frac{n(n-2)-2}{3}}
   ```

3. $`n=14\cdot2^t+1`$ のとき

   ```math
   \boxed{K(n)=\frac{n(n-2)}{3}}
   ```

4. $`n=18\cdot2^t+1`$ のとき

   ```math
   \boxed{K(n)=\frac{n(n-2)-2}{3}}
   ```

各系列は $`t\geq0`$ で成立する。

**証明**：各系列の直線配置の構成については、参考文献を参照。

**初期値**

| 系列 | $`t=0`$ | $`t=1`$ | $`t=2`$ | $`t=3`$ |
|---|---:|---:|---:|---:|
| $`2\cdot2^t+1`$ | 3 | 5 | 9 | 17 |
| $`6\cdot2^t+1`$ | 7 | 13 | 25 | 49 |
| $`14\cdot2^t+1`$ | 15 | 29 | 57 | 113 |
| $`18\cdot2^t+1`$ | 19 | 37 | 73 | 145 |

**注意**

$`3\cdot2^t+1`$ は独立した系列ではない。$`t\geq1`$ では

```math
3\cdot2^t+1=6\cdot2^{t-1}+1
```

となり、第2系列と重複する。$`t=0`$ の $`n=4`$ については、別途 $`K(4)=2`$ が確定している。

**参考文献**

1. N. Bartholdi, J. Blanc, S. Loisel, [On Simple Arrangements of Lines and Pseudo-Lines in P² and R² with the Maximum Number of Triangles](https://arxiv.org/abs/0706.0723) (2007).
2. R. Parpalak and D. Utkin, [The 18·2ᵗ+1 Triangle-Maximal Series of Straight Lines](https://arxiv.org/abs/2604.22035) (2026).
3. [Wolfram MathWorld – Kobon Triangle](https://mathworld.wolfram.com/KobonTriangle.html).
