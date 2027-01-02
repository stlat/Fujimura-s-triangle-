# 基本定理集

## 1. このページの目的

このページでは、直線配置・射影平面・平面グラフに関する既知の基本定理のうち、藤村の三角形問題の研究に利用できるものを整理する。

個別の Kobon 配置に固有の補題ではなく、直線配置一般に適用できる定理・恒等式を扱う。既知定理、そこから導かれる系、定義段階の事項を区別する。

- **既知定理**：文献で成立が確認されている定理。
- **恒等式・系**：配置の条件から代数的に導かれる関係。
- **形式化上の状態**：Lean で証明済みの代数部分と、幾何学的仮定・定理として別途必要な部分を区別する。

本ページの $n$ は直線配置に含まれる直線の本数を表す。射影平面上の面数を扱うときは $p_k$ を $k$ 辺面の個数とする。

## 2. 射影双対性

### 定理 2.1：点と直線の射影双対性

実射影平面の点 $(x:y:z)$ と直線 $ax+by+cz=0$ を対応させると、点と直線の役割を交換する双対対応が得られる。適切な座標同一視の下で、この対応は対合となり、結合関係を保存する。

$$
(x:y:z)\\in (a:b:c)^*
\\quad\\Longleftrightarrow\\quad
(a:b:c)\\in (x:y:z)^*.
$$

これは内積の対称性
$$
ax+by+cz=xa+yb+zc
$$
に対応する。

**適用上の注意：** 射影座標は零ベクトルを除き、非零スカラー倍を同一視する。双対性は点と直線の役割を交換するものであり、同じ座標三つ組を用いることだけで射影平面の全構造が定義されるわけではない。

**藤村問題への用途：** 点配置に関する定理を直線配置の交点に関する定理へ移す際の基礎となる。

**形式化状況：** Lean の HomogVec と incident_dual_iff は整数座標での内積対称性を表す。射影同値関係（非零スカラー倍）と実数座標の構造は別途必要。

## 3. シルベスター＝ガライの定理

### 定理 3.1：シルベスター＝ガライの定理

実射影平面上の有限個の相異なる点がすべて同一直線上にあるのではないとする。このとき、配置内のちょうど2点を通る直線（ordinary line）が少なくとも1本存在する。

### 系 3.2：双対形（単純交点の存在）

有限個の相異なる直線がすべて一点を通るのではないとする。このとき、ちょうど2本の配置直線が通る交点が少なくとも1つ存在する。

この交点を**単純交点**と呼ぶ。3本以上の直線が同一点を通る交点とは区別する。

**適用上の注意：** 「ちょうど2本」は幾何学的に異なる直線の本数で数える。直線をリストに重複登録したときのリスト要素数とは異なる。また、全直線が一点に集まる退化配置は除外する。

**藤村問題への用途：** 直線配置に多重交点が存在する場合でも、非退化条件の下で単純交点が必ず存在することを保証する。配置の交点構造を場合分けする際の基礎となる。

**形式化状況：** hasOrdinaryIntersection は指定点に通る直線数を数える述語にとどまる。非退化条件を含む存在定理は未形式化。

出典：Sylvester の問題と通常直線による定式化、およびその歴史については [Fractional Sylvester–Gallai theorems](https://pmc.ncbi.nlm.nih.gov/articles/PMC3845162/) を参照。

## 4. ザスラフスキーの定理

### 定理 4.1：特性多項式と領域数

実アフィン空間 $\\mathbb R^d$ の有限超平面配置 $\\mathcal A$ の特性多項式を $\\chi_{\\mathcal A}(t)$ とする。領域数 $r(\\mathcal A)$ は

$$
r(\\mathcal A)=(-1)^d\\chi_{\\mathcal A}(-1)
$$

で与えられる。

有界領域数 $b(\\mathcal A)$ は、配置の階数を $\\operatorname{rank}(\\mathcal A)$ として

$$
b(\\mathcal A)=(-1)^{\\operatorname{rank}(\\mathcal A)}
\\chi_{\\mathcal A}(1)
$$

で与えられる。

### 系 4.2：一般位置にある $n$ 本の直線

ユークリッド平面上で、どの2本も平行でなく、どの3本も一点に集まらない $n$ 本の直線配置では、

$$
\\chi_{\\mathcal A}(t)
=t^2-nt+\\binom n2.
$$

したがって、全領域数は

$$
\\boxed{r(n)=\\frac{n(n+1)}2+1}
$$

有界領域数は

$$
\\boxed{b(n)=\\frac{(n-1)(n-2)}2}
$$

となる。

**適用上の注意：** ここでの領域数はユークリッド平面上のアフィン配置に対するもの。実射影平面の面数と混同しない。また、一般位置の条件を外すと特性多項式および領域数の式は変わる。

**藤村問題への用途：** 直線配置が作る領域の総数を評価する基準となる。三角形以外の多角形領域を含めた面数の議論や、配置の追加による領域数の変化を検討する際に使える。

**形式化状況：** charPolyGeneral の評価と2つの領域数公式の代数的等式は Lean で形式化されている。ザスラフスキーの定理そのもの、すなわち幾何学的領域数と特性多項式を結ぶ部分は別途形式化が必要。

出典：
- [Zaslavsky's theorem — survey](https://s-murai.w.waseda.jp/papers/SurveyHessenberg.pdf)
- [Hyperplane Arrangements: Intersection Posets, Characteristic Polynomials, and Regions](https://math.mit.edu/research/highschool/primes/materials/2017/conf/Chen-Wang.pdf)

## 5. 射影直線配置の面数恒等式

以下では、実射影平面上の単純な $n$ 本の直線配置を考える。単純とは、どの2本も一点で交わり、3本以上が一点に集まらないことをいう。$p_k$ は $k$ 辺面の個数とする。

### 定理 5.1：単純射影配置の頂点・辺・面数

$$
V=\\binom n2,\\qquad
E=n(n-1),\\qquad
F=\\binom n2+1.
$$

また、射影平面の Euler の公式は

$$
V-E+F=1
$$

である。

### 定理 5.2：三角形数と高辺数の恒等式

各面の辺数が3以上であり、各辺がちょうど2つの面に接することから、

$$
\\sum_{k\\geq3}p_k=F,
\\qquad
\\sum_{k\\geq3}kp_k=2E.
$$

したがって、

$$
\\boxed{
p_3=4+\\sum_{k\\geq5}(k-4)p_k
}
$$

が成立する。

四角形の項は係数が0となるため、この恒等式には現れない。

### 系 5.3：三角形だけで構成される単純射影配置

すべての面が三角形であるならば $p_k=0\\ (k\\geq4)$ なので、

$$
p_3=4.
$$

さらに $F=p_3$ と $F=\\binom n2+1$ より、

$$
\\binom n2+1=4.
$$

したがって $n=3$ である。

**適用上の注意：** この結論は、単純な実射影直線配置についてのもの。ユークリッド平面の有界領域だけを数える場合や、平行線・多重交点を許す場合にそのまま適用してはならない。

**藤村問題への用途：** 射影配置で三角形以外の面が必ずどれだけ必要になるかを、面数の恒等式から評価できる。特に「すべての面が三角形」という条件が直線本数を強く制約することを示す。

**形式化状況：** triangle_balance_identity はこの恒等式の有限和版を形式化している。ただし、SimpleFaceCounts の面数・辺数条件が実際の射影配置から導かれる幾何学的構成は別途必要。$n=3$ の結論も、面数条件を用いて追加証明する必要がある。

## 6. Levi の三角形下界

### 定理 6.1：Levi の定理

実射影平面上の非自明な $n$ 本の直線配置では、三角形面の個数 $p_3$ は

$$
\\boxed{p_3\\geq n}
$$

を満たす。

より強く、配置内の各直線は少なくとも3個の三角形面の辺を含む。

この定理は擬直線配置にも拡張される。

### 系 6.2：高辺面の過剰量に対する下界

定理 5.2 と Levi の定理を合わせると、

$$
4+\\sum_{k\\geq5}(k-4)p_k=p_3\\geq n
$$

より、

$$
\\boxed{
\\sum_{k\\geq5}(k-4)p_k\\geq n-4
}
$$

を得る。

**適用上の注意：** Levi の定理は実射影平面上の直線配置に関するもの。ユークリッド平面の有界領域だけを数える場合の三角形数下界と同一視しない。

**藤村問題への用途：** 射影配置において、直線本数に比例する数の三角形面が必要となることを示す。さらに定理 5.2 と組み合わせることで、三角形以外の高辺面が担う過剰辺数の下界を得られる。

**形式化状況：** levi_implies_excess_lower_bound は Levi の不等式を仮定して系 6.2 を導く部分を形式化している。Levi の幾何学的定理自体は未形式化。

出典：
- S. Felsner and J. E. Goodman, *Pseudoline Arrangements*, *Handbook of Discrete and Computational Geometry* の章。[章 PDF](https://page.math.tu-berlin.de/~felsner/Buch/gga-book.pdf)（Proposition 5.13, Theorem 5.14）。
- J.-P. Roudneff, “Arrangements of Lines with a Minimum Number of Triangles Are Simple,” *Discrete & Computational Geometry* 3 (1988), 97–102。[論文 PDF](https://link.springer.com/content/pdf/10.1007/BF02187900.pdf)。

## 7. Roudneff の四角形・五角形不等式

### 定理 7.1：Roudneff の不等式

実射影平面上の単純な $n$ 本の直線配置（$n\\geq4$）について、四角形面の個数を $p_4$、五角形面の個数を $p_5$ とすると、

$$
\\boxed{4p_4+5p_5\\geq3n}
$$

が成立する。

**適用上の注意：** 単純配置という仮定と $n\\geq4$ を省略してはならない。この不等式は Levi の定理とは別の、より具体的に四角形・五角形の個数を制約する結果である。

**藤村問題への用途：** 単純射影配置における四角形・五角形の最低必要量を評価する。面数恒等式と併用することで、面の辺数分布をさらに制約できる。

**形式化状況：** satisfiesRoudneff は不等式を述語として定義しただけであり、定理の証明は含まない。

出典：J.-P. Roudneff, “Quadrilaterals and pentagons in arrangements of lines,” *Geometriae Dedicata* 23 (2004)。[書誌情報・概要](https://www.deepdyve.com/browse/journals/0046-5755/2004/v23/i2?rows=10&start=0)。

## 8. ゾーン定理

### 定義 8.1：直線のゾーン

平面上の直線配置 $\\mathcal A$ と、配置に追加する直線 $\\ell$ を考える。$\\ell$ と交わる配置の面全体を $\\ell$ のゾーンと呼ぶ。ゾーンの複雑度は、ゾーンに含まれる面の辺数の総和として定義する（共有境界をどのように数えるかは定義に従う）。

### 定理 8.2：ゾーン定理

$n$ 本の直線配置における任意の1本の直線のゾーンの複雑度は、$n$ に関して線形である。

すなわち、ある絶対定数 $C$ が存在して、

$$
\\operatorname{zoneComplexity}(\\ell,\\mathcal A)\\leq Cn
$$

となる。標準的な証明では左右の境界辺をそれぞれ $5n$ 以下と評価し、合計 $10n$ 以下を得る定式化がある。

**適用上の注意：** ゾーン複雑度の定義（面の辺数の合計、共有辺の重複計数など）と、配置直線と追加直線の一般位置条件を明記する。係数19を用いる根拠は確認できていないため、本ページでは採用しない。

**藤村問題への用途：** 直線を1本追加したとき、その直線が通過する領域の総境界複雑度が線形に抑えられることを示す。配置を逐次構成する議論や、追加直線による領域分割の解析に利用できる。

**形式化状況：** satisfiesZoneBound は特定係数の不等式を定義しているだけで、ゾーン複雑度の幾何学的定義も上界の証明も含まない。係数19の述語をゾーン定理の形式化として扱ってはならない。

出典：
- [Computational Geometry — Arrangements and Duality, Zone Theorem](https://www.cise.ufl.edu/~sitharam/COURSES/CG/kreveldarrange.pdf)
- [University of Maryland, Line Arrangements and Zone Theorem](https://www.cs.umd.edu/class/spring2020/cmsc754/Lects/lect14-slides-all.pdf)

## 9. 符号ベクトルと領域

### 定義 9.1：符号ベクトル

直線配置の各直線に対し、点がその直線のどちら側にあるか、または直線上にあるかを記録する。符号は

$$
\\{-,0,+\\}
$$

の3値で表す。$0$ は点が直線上にあることを示す。

### 定理 9.2：領域内での符号の一定性

直線配置の補集合の各連結領域では、各直線に対する符号は一定である。したがって各領域は1つの符号ベクトルに対応する。

ただし、異なる符号ベクトルが常に実現可能とは限らず、実現可能な符号ベクトルの集合が領域構造を表す。

**藤村問題への用途：** 交点・領域の組合せ構造を符号列として扱い、配置の実現可能性や領域の隣接関係を組合せ的に整理できる。有向マトロイドのコベクトルとの接続にもなる。

**形式化状況：** SignPattern := List Bool は正負の2値しか持たず、直線上を表す $0$ を扱えない。3値型への変更と、符号ベクトルの実現可能性の定義が必要。

## 10. ReLU ネットワークへの応用

### 系 10.1：2次元・1層 ReLU の線形領域数上界

2次元入力に対する1層の $n$ 個の ReLU ユニットについて、各ユニットの活性境界が直線で与えられるとする。このとき、活性パターンが一定となる領域数は、直線配置の領域数以下である。

したがって、

$$
\\boxed{
R_{\\mathrm{ReLU}}(n)\\leq\\frac{n(n+1)}2+1
}
$$

である。

**適用上の注意：** これは各ユニットの境界が直線である2次元・1層の場合の上界であり、一般の深層ネットワークや高次元入力にそのまま適用できない。また、活性パターン数と線形領域数の対応を明確にする必要がある。

**形式化状況：** relu2DRegionBound は上界の述語を定義しただけで、ReLU ネットワークから直線配置への対応および上界の証明は含まない。

## 11. 今後の形式化方針

優先順位は次のとおりとする。

1. 定理 5.2 の面数恒等式について、射影配置の頂点・辺・面の定義から導く。
2. Levi の定理を、各直線に接する三角形数の数え上げとして形式化する。
3. Roudneff の不等式を、単純配置の面数分布に対する定理として形式化する。
4. ザスラフスキーの定理を、交差半順序集合・特性多項式・領域数の対応として形式化する。
5. シルベスター＝ガライの双対形を、射影的な直線の同値関係と非退化条件を含めて形式化する。
6. ゾーン定理はゾーン複雑度の定義を確定してから形式化する。

Lean で不等式や述語を定義しただけのものを、幾何学的定理の証明済み結果として扱わない。

## 12. 参考文献

1. J. Sylvester / T. Gallai に由来する Sylvester–Gallai theorem の概説：[Fractional Sylvester–Gallai theorems](https://pmc.ncbi.nlm.nih.gov/articles/PMC3845162/)。
2. T. Zaslavsky, “Facing up to arrangements: Face-count formulas for partitions of space by hyperplanes,” *Memoirs of the AMS* 154 (1975)。[著者の出版物一覧](https://people.math.binghamton.edu/zaslav/Tpapers/index.html)。
3. S. Felsner and J. E. Goodman, *Pseudoline Arrangements*, *Handbook of Discrete and Computational Geometry*。[章 PDF](https://page.math.tu-berlin.de/~felsner/Buch/gga-book.pdf)。
4. J.-P. Roudneff, “Arrangements of Lines with a Minimum Number of Triangles Are Simple,” *Discrete & Computational Geometry* 3 (1988), 97–102。[論文 PDF](https://link.springer.com/content/pdf/10.1007/BF02187900.pdf)。
5. J.-P. Roudneff, “Quadrilaterals and pentagons in arrangements of lines,” *Geometriae Dedicata* 23 (2004)。[書誌情報・概要](https://www.deepdyve.com/browse/journals/0046-5755/2004/v23/i2?rows=10&start=0)。
6. M. de Berg, O. Cheong, M. van Kreveld and M. Overmars, *Computational Geometry: Algorithms and Applications*, Zone Theorem。[関連講義資料](https://www.cise.ufl.edu/~sitharam/COURSES/CG/kreveldarrange.pdf)。
