<div align="center">

![Progression Globale](data/img/progression_globale.png)

![Progression Chapitres](data/img/progression_chapitres.png)

</div>

**329** Théorèmes à réviser sur **341** au total

# 📚 Révisions pour le 16/10/2026

**15** Théorèmes

## 1. Rang de la transposée

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Algèbre linéaire
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $u \in \mathcal{L}(E,F)$. Alors, on a l'égalité suivante entre le rang de l'application linéaire et le rang de sa transposée :
$$\text{rg}(u) = \text{rg}(u^*)$$

Version matricielle, si $A \in \mathcal{M}_{m,n}(\mathbb{K})$, on a :
$$\text{rg}(A) = \text{rg}(A^T)$$

---

</details>

## 2. Espace de Banach

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Topologie
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(E, \|\cdot\|)$ un espace vectoriel normé sur $\mathbb{K}$. On dit que $E$ est un espace de Banach si $(E, \|\cdot\|)$ est complet pour la distance induite par la norme.

---

</details>

## 3. Morphisme entre un espace vectoriel de dimension finie et son dual

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Algèbre linéaire
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $E$ un $\mathbb{K}$-espace vectoriel de dimension finie. La donnée d'un morphisme $\varphi : E \to E^*$ équivaut à la donnée d'une forme bilinéaire $\psi : E \times E \to \mathbb{K}$ définie par :
$$\psi(x,y) = \varphi(x)(y), \quad \forall x,y \in E$$

De plus, $\varphi$ est un isomorphisme si et seulement si $\psi$ est non dégénérée.<br>
Par exemple, $\psi : (A,B) \in \mathcal{M}_n(\mathbb{K}) \times \mathcal{M}_n(\mathbb{K}) \mapsto \text{tr}(AB)$ est une forme bilinéaire non dégénérée sur $\mathcal{M}_n(\mathbb{K})$ et l'application $\varphi : A \in \mathcal{M}_n(\mathbb{K}) \mapsto \operatorname{tr}(A,.) \in \mathcal{M}_n(\mathbb{K})^*$ est un isomorphisme.

---

</details>

## 4. Ouvert connexe

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Topologie
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(E, \|\cdot\|)$ un espace vectoriel normé et $U \subset E$ un ouvert. $U$ est connexe si et seulement si $U$ est connexe par arcs.

---

</details>

## 5. Continuité d'une application linéaire entre deux espaces vectoriels normés

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Topologie
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soient $E$ et $F$ deux espaces vectoriels normés sur le corps $\mathbb{K}$.<br>
Une application linéaire $T : E \to F$ est **continue** si et seulement si elle est bornée, c'est-à-dire si et seulement si :
$$\exists M > 0, \forall x \in E, \quad \|T(x)\|_F \le M \|x\|_E$$

---

</details>

## 6. Orthogonaux et opérations ensemblistes

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Algèbre linéaire
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $E$ un $\mathbb{K}$-espace vectoriel de dimension finie et soient $F_1, F_2 \subset E$ et $G_1, G_2 \subset E^*$. Alors, on a les propriétés suivantes :

1. $(F_1 \cup F_2)^\perp = F_1^\perp \cap F_2^\perp$
2. $F_1^\perp + F_2^\perp \subset (F_1 \cap F_2)^\perp$
3. $(G_1 \cup G_2)^\circ = G_1^\circ \cap G_2^\circ$
4. $G_1^\circ + G_2^\circ \subset (G_1 \cap G_2)^\circ$

---

</details>

## 7. Caractérisation de la complétude par les séries absolument convergentes

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Topologie
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(E, \|\cdot\|)$ un espace vectoriel normé. $E$ est complet si et seulement si toute série absolument convergente d'éléments de $E$ est convergente dans $E$.
C'est-à-dire, si pour toute suite $(u_n) \in E^{\mathbb{N}}$, la condition $\sum\limits_{n=0}^{\infty} \|u_n\| < \infty$ implique que la série $\sum u_n$ converge dans $E$.

---

</details>

## 8. Isomorphismes canoniques de dualité : noyaux et images

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Algèbre linéaire
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(E, F)$ deux $\mathbb{K}$-espaces vectoriels de dimension finie et soit $u \in \mathcal{L}(E,F)$. Alors, on a les isomorphismes canoniques de dualité suivants :

- $\text{Ker}(u^*) \cong (F/\text{Im}(u))^*$
- $\text{Im}(u^*) \cong (E/\text{Ker}(u))^*  \cong \text{Im}(u)^*$

---

</details>

## 9. Condition suffisante pour que $\mathcal{L}(E, F)$ soit un espace de Banach

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Topologie
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Il suffit que $F$ soit un espace de Banach (ie. un espace vectoriel normé complet) pour que l'espace $\mathcal{L}(E, F)$ des applications linéaires continues de $E$ dans $F$ soit lui-même un espace de Banach.

<details>
<summary>Idée de preuve</summary>

---

Soit $(T_n)_{n \in \mathbb{N}}$ une suite de Cauchy dans $\mathcal{L}(E, F)$. Pour tout $x \in E$, la suite $(T_n(x))_{n \in \mathbb{N}}$ est une suite de Cauchy dans $F$, donc elle converge vers un élément $T(x) \in F$. On définit ainsi une application $T : E \to F$ par $T(x) = \lim_{n \to \infty} T_n(x)$. Il reste à montrer que $T$ est linéaire et continue, et que $T_n \to T$ dans $\mathcal{L}(E, F)$. On pourra utiliser le fait que $T_n$ est bornée et que la norme est continue pour conclure.

</details>

---

</details>

## 10. Prolongement d'une application linéaire continue sur un sous-espace vectoriel dense

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Topologie
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $E$ un espace vectoriel normé et $F$ un espace de Banach. Soit $G$ un sous-espace vectoriel dense de $E$ et soit $T : G \to F$ une application linéaire continue. Alors, il existe une unique application linéaire continue $\tilde{T} : E \to F$ qui prolonge $T$, c'est-à-dire telle que $\tilde{T}|_G = T$. De plus, on a :
$$\|\tilde{T}\| = \|T\|$$

---

</details>

## 11. Morphismes canoniques entre les quotients et les orthogonaux

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Algèbre linéaire
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $E$ un $\mathbb{K}$-espace vectoriel et soit $F \subset E, G \subset E^*$. Alors, on a les morphismes canoniques suivants :
$$E^*/F^\perp \cong F^* \quad \text{et} \quad E/G^\circ \cong G^*$$

Le premier est un isomorphisme, le second un morphisme injectif. De plus, si $E$ est de dimension finie, le second est également un isomorphisme.

---

</details>

## 12. Comparaison des normes en dimension finie

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Topologie
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $E$ un espace vectoriel de dimension finie sur $\mathbb{K}$. Toutes les normes sur $E$ sont équivalentes.
C'est-à-dire que pour toutes normes $\|\cdot\|_1$ et $\|\cdot\|_2$ sur $E$, il existe deux réels $\alpha, \beta > 0$ tels que :
$$\forall x \in E, \quad \alpha \|x\|_1 \le \|x\|_2 \le \beta \|x\|_1$$

---

</details>

## 13. Sous-multiplicativité de la norme d'opérateur

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Topologie
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soient $E$, $F$ et $G$ trois espaces vectoriels normés et soient $T : E \to F$ et $S : F \to G$ deux applications linéaires continues. Alors, l'application composée $S \circ T : E \to G$ est continue et sa norme satisfait l'inégalité suivante :
$$\|S \circ T\| \le \|S\| \cdot \|T\|$$

---

</details>

## 14. Continuité de la norme sur une espace vectoriel normé

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Topologie
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $E$ un espace vectoriel normé. La norme $\|\cdot\| : E \to \mathbb{R}$ est une application continue. En effet, pour tout $x, y \in E$, on a :
$$|\|x\| - \|y\|| \le \|x - y\|$$
Cette inégalité anti-triangulaire montre que la norme est Lipschitzienne avec une constante de Lipschitz égale à 1, ce qui implique sa continuité.

---

</details>

## 15. Norme d'une application linéaire

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Topologie
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $T : E \to F$ une application linéaire continue entre deux espaces vectoriels normés. La **norme** de $T$ est définie par :
$$\|T\| = \inf \{ M > 0 : \forall x \in E, \|T(x)\|_F \le M \|x\|_E \} = \max_{\|x\|_E = 1} \|T(x)\|_F$$
Cette norme est également appelée **norme d'opérateur** ou **norme subordonnée** et plus rarement **norme triple**.

---

</details>

<br>

# 📚 Révisions pour le 17/10/2026

**3** Théorèmes

## 1. Anneau euclidien

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Anneaux
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Un anneau commutatif intègre $A$ est dit **euclidien** s'il existe une application $\varphi : A \setminus \{0\} \to \mathbb{N}$, appelé stathme, tel que :
$$\forall (a, b) \in A \times A \setminus \{0\}, \exists (q, r) \in A^2, \quad a = bq + r \quad \text{avec} \quad r = 0 \text{ ou } \varphi(r) < \varphi(b)$$

De plus, tout anneau **euclidien** est **principal**.

<details>
<summary>Exemples</summary>

---

- L'anneau $\mathbb{Z}$ avec le stathme $\varphi(n) = |n|$.
- L'anneau des entiers de Gauss $\mathbb{Z}[i]$ avec le stathme $\varphi(a+ib) = a^2 + b^2$.
- L'anneau des polynômes $k[X]$ sur un corps $k$ avec le stathme $\varphi(P) = \deg(P)$.

L'algorithme de la division euclidienne fonctionne dans $A[X]$ pour tout anneau commutatif $A$, à condition que le diviseur possède un coefficient dominant inversible dans $A$.

</details>

---

</details>

## 2. Théorème de limite de la dérivée

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Fonctions vectorielles
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(E, \|\cdot\|)$ un $\mathbb{K}$-espace vectoriel de dimension finie. Soit $I$ un intervalle de $\mathbb{R}$ et $a \in I$. Soit $f : I \to E$ une fonction continue sur $I$ et dérivable sur $I \setminus \{a\}$.
Si $f'(x) \xrightarrow[x \to a]{} l$ existe (avec $l \in E$), alors $f$ est dérivable en $a$ et $f'(a) = l$.
La fonction $f'$ est alors continue en $a$.

---

</details>

## 3. Théorème de dérivation d'une suite de fonctions

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Fonctions vectorielles
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $I$ un intervalle de $\mathbb{R}$ et $(E, \|\cdot\|)$ un espace de Banach (espace vectoriel normé complet). Soit $(f_n)_{n \in \mathbb{N}}$ une suite de fonctions de classe $\mathcal{C}^1$ de $I$ vers $E$. Supposons que :

1. Il existe un point $x_0 \in I$ tel que la suite $(f_n(x_0))_{n \in \mathbb{N}}$ converge dans $E$.
2. La suite des dérivées $(f_n')_{n \in \mathbb{N}}$ converge uniformément sur tout segment de $I$ vers une fonction $g : I \to E$.

Alors :

- La suite $(f_n)_{n \in \mathbb{N}}$ converge uniformément sur tout segment de $I$ vers une fonction $f : I \to E$.
- La fonction $f$ est de classe $\mathcal{C}^1$ sur $I$ et sa dérivée est $f' = g$.

---

</details>

<br>

# 📚 Révisions pour le 18/10/2026

**9** Théorèmes

## 1. Factorisation de $a^n - b^n$

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Analyse réelle
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soient $a, b \in \mathbb{C}$ et $n \in \mathbb{N}^*$. On a :
$$a^n - b^n = (a-b) \sum_{k=0}^{n-1} a^{n-1-k} b^k$$

---

</details>

## 2. Points intérieurs, adhérents, isolés et d'accumulation

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Topologie
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(E, d)$ un espace métrique et $A \subseteq E$.

Un point $x \in E$ est **intérieur** à $A$ s'il existe $r > 0$ tel que
$B(x, r) \subseteq A.$

Un point $x \in E$ est **adhérent** à $A$ si
$\forall r > 0, \quad B(x, r) \cap A \neq \emptyset.$

Un point $x \in A$ est **isolé** dans $A$ s'il existe $r > 0$ tel que
$B(x, r) \cap A = \{x\}.$
A est dit **discret** si tous ses points sont isolés.

Un point $x \in E$ est un **point d'accumulation** de $A$ si
$\forall r > 0, \quad B(x, r) \cap (A \setminus \{x\}) \neq \emptyset.$
$$\overline{A} = \text{Acc}(A) \sqcup \text{Isol}(A)$$

---

</details>

## 3. Applications lipschitziennes et isométries

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Topologie
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soient $(E, d_E)$ et $(F, d_F)$ deux espaces métriques. Une application $f : E \to F$ est dite $L$-lipschitzienne, où $L \ge 0$, si
$$\forall x, y \in E, \quad d_F(f(x), f(y)) \le L d_E(x, y).$$

Une application $f : E \to F$ est une isométrie si elle préserve les distances, c'est-à-dire si
$$\forall x, y \in E, \quad d_F(f(x), f(y)) = d_E(x, y).$$
Toute isométrie est injective et $1$-lipschitzienne. Si elle est bijective, on parle d'une isométrie de $E$ sur $F$.

---

</details>

## 4. Diamètre

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Topologie
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(E, d)$ un espace métrique et $A \subseteq E$. Le diamètre de $A$ est défini par :
$$\text{diam}(A) = \sup\{d(x, y) : x, y \in A\}$$

A est borné ssi $\text{diam}(A) < +\infty$
$$\iff \exists x_0 \in E, r > 0, \text{ tel que } A \subseteq B(x_0, r)$$
$$\iff \forall x_0 \in E, \exists r > 0, \text{ tel que } A \subseteq B(x_0, r)$$

---

</details>

## 5. Ensemble connexe

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Topologie
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Un espace métrique $E$ est connexe ssi :

- $\nexists (U, V) \in \mathcal{P}(E)^2, \quad U, V \text{ ouverts non-vides}, \quad E = U \sqcup V$
- $\forall A \subseteq E, \quad (A \text{ ouvert et fermé}) \implies A \in \{\emptyset, E\}$
- $f \in \mathcal{C}(E, \{0, 1\}) \implies f \text{ est constante}$

---

</details>

## 6. Distance

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Topologie
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $E$ un ensemble. Une distance sur $E$ est une application $d : E \times E \to \mathbb{R}_+$ vérifiant :

1. Séparation : $d(x, y) = 0 \iff x = y$
2. Symétrie : $d(x, y) = d(y, x)$
3. Inégalité triangulaire : $d(x, z) \le d(x, y) + d(y, z)$

<details>
<summary>quatre exemples usuels</summary>

---

- Si $(E, \|\cdot\|)$ est un espace vectoriel normé, alors $d(x, y) = \|x-y\|$ est une distance sur $E$.
- Sur $\overline{\mathbb{R}} = \mathbb{R} \cup \{-\infty, +\infty\}$, on pose $\arctan(-\infty) = -\frac{\pi}{2}$ et $\arctan(+\infty) = \frac{\pi}{2}$. Alors
  $$d(x, y) = |\arctan(x) - \arctan(y)|$$
  est une distance sur $\overline{\mathbb{R}}$.
- La distance discrète sur un ensemble $E$ est définie par
  $$d(x, y) = \mathbf{1}_{x \neq y}.$$
- Soit $E^{\mathbb{N}}$ l'ensemble des suites à valeurs dans un ensemble $E$. La formule
  $$d(U, V) = 2^{-\inf\{k \in \mathbb{N} : U_k \neq V_k\}}$$
  (avec la convention que l'infimum vaut $+\infty$ si $U = V$)
  définit une distance ultra-métrique sur $E^{\mathbb{N}}$, c'est-à-dire qu'elle vérifie
  $$d(U, W) \le \max(d(U, V), d(V, W)).$$

</details>

---

</details>

## 7. Théorème de Heine

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Topologie
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $f : E \to F$ une application continue d'un espace métrique compact $E$ dans un espace métrique $F$.
Alors $f$ est uniformément continue sur $E$, c'est-à-dire :
$$\forall \varepsilon > 0, \exists \delta > 0, \forall x, y \in E, d_E(x, y) < \delta \implies d_F(f(x), f(y)) < \varepsilon$$

---

</details>

## 8. Homéomorphisme

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Topologie
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Une application $f : E \to F$ entre deux espaces métriques est un homéomorphisme si :

$(i)$ $f$ est bijective

$(ii)$ $f$ est continue

$(iii)$ $f^{-1}$ est continue

---

</details>

## 9. Intérieur et adhérence des opérations ensemblistes

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Topologie
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(E, d)$ un espace métrique. Pour toutes parties $A, B \subseteq E$ :
$$\mathring{E \setminus A} = E \setminus \overline{A}, \qquad \overline{E \setminus A} = E \setminus \mathring{A}$$
$$\mathring{A \setminus B} = \mathring{A} \setminus \overline{B}, \qquad \overline{A \setminus B} \subseteq \overline{A} \setminus \mathring{B}$$

De plus :
$$\mathring{A} \cup \mathring{B} \subseteq \mathring{A \cup B}, \qquad \overline{A \cup B} = \overline{A} \cup \overline{B}$$
$$\mathring{A \cap B} = \mathring{A} \cap \mathring{B}, \qquad \overline{A \cap B} \subseteq \overline{A} \cap \overline{B}$$

---

</details>

<br>

# 📚 Révisions pour le 20/10/2026

**5** Théorèmes

## 1. Théorème du rang

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Algèbre linéaire
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soient $E$ et $F$ deux espaces vectoriels sur un corps $\mathbb{k}$. Soit $u \in \mathcal{L}(E, F)$. Alors :
$$u \text{ induit un isomorphisme } \bar{u} :{E}/{\text{Ker}(u)} \cong \text{Im}(u)$$

Si de plus $E$ et $F$ sont de dimension finie, alors :
$$\dim(E) = \dim(\text{Ker}(u)) + \text{rg}(u)$$
où $\text{Ker}(u)$ est le noyau de $u$ et $\text{rg}(u) = \dim(\text{Im}(u))$ est le rang de $u$.

---

</details>

## 2. Déterminant et propriétés

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Algèbre linéaire
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $E$ un $K$-espace vectoriel de dimension finie $n$, $B$ une base de $E$. Le déterminant est l'unique forme n-linéaire alternée sur $E^n$ qui prend la valeur $1$ sur $B$, notée $\operatorname{det}_B$.

De plus, on a les propriétés suivantes :

1. $\mathcal{A}_n(E) = \operatorname{Vect}(\operatorname{det}_B)$
2. $\operatorname{det}_C = \operatorname{det}_C(B) \cdot \operatorname{det}_B$ pour toute autre base $C$ de $E$.
3. $\operatorname{det}(u) := \operatorname{det}_{B}(u(B))$, ne dépend pas de la base $B$ choisie.
4. $\operatorname{det}(u \circ v) = \operatorname{det}(u) \cdot \operatorname{det}(v)$ pour toutes applications linéaires $u, v : E \to E$.

---

</details>

## 3. Forme n-linéaire symétrique, antisymétrique et alternée

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Algèbre linéaire
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

On appelle forme n-linéaire sur un $\mathbb{K}$-espace vectoriel $E$ une application $f : E^n \to \mathbb{K}$ qui est linéaire par rapport à chacune de ses variables.

1. Une forme n-linéaire est **symétrique** si pour toute permutation $\sigma \in S_n$, on a :
   $$f(v_{\sigma(1)}, v_{\sigma(2)}, \ldots, v_{\sigma(n)}) = f(v_1, v_2, \ldots, v_n)$$
2. Une forme n-linéaire est **antisymétrique** si pour toute permutation $\sigma \in S_n$, on a :
   $$f(v_{\sigma(1)}, v_{\sigma(2)}, \ldots, v_{\sigma(n)}) = \epsilon(\sigma) f(v_1, v_2, \ldots, v_n)$$
3. Une forme n-linéaire est **alternée**
   si pour tout $v_1, \ldots, v_n \in E$, si deux de ces vecteurs sont égaux, alors $f(v_1, \ldots, v_n) = 0$.

On a les implications suivantes :

- Toute forme alternée est antisymétrique.
- Si le corps de base $\mathbb{K}$ est de caractéristique différente de 2, alors toute forme antisymétrique est alternée.

---

</details>

## 4. Théorème de continuité d'une intégrale à paramètre

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Intégration de Lebesgue
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $I$ un intervalle de $\mathbb{R}$ (ou un espace métrique) $(E, \mathcal{A}, \mu)$ un espace mesuré. Soit $f : E \times I \to \mathbb{C}$ telle que :

1. Pour tout $t \in I$, la fonction $x \mapsto f(x, t)$ est mesurable.
2. Pour $\mu$-presque tout $x \in E$, la fonction $t \mapsto f(x, t)$ est continue sur $I$.
3. Il existe $\varphi$ intégrable sur $E$ telle que pour tout $t \in I$ et pour $\mu$-presque tout $x \in E$, $|f(x, t)| \le \varphi(t)$.

Alors la fonction $F : x \mapsto \int_I f(x, t) dt$ est bien définie et continue sur $I$.

---

</details>

## 5. Théorème chinois, version générale

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Anneaux
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $A$ un anneau (commutatif). Soient $I, J$ deux idéaux de $A$. Si $I$ et $J$ sont comaximaux, _ie._ $I + J = A$, alors $I \cap J = IJ$ où
$$IJ = \left\{ \sum\limits_{k=1}^n x_k y_k \mid n \in \mathbb{N}^*, x_k \in I, y_k \in J \right\}$$
et on a l'isomorphisme d'anneaux :
$$A/(I \cap J) \cong A/I \times A/J$$

Plus généralement : soient $I_1, \dots, I_n$ des idéaux de $A$.
On considère le morphisme d'anneaux :
$$\phi : A \to A/I_1 \times \dots \times A/I_n$$
$$x \mapsto (x \pmod{I_1}, \dots, x \pmod{I_n})$$

1. Le noyau de $\phi$ est $\text{Ker}(\phi) = \bigcap\limits_{i=1}^n I_i$.
2. Si les idéaux sont deux à deux comaximaux (i.e. $I_i + I_j = A$ pour $i \neq j$), alors :
   - $\prod\limits_{i=1}^n I_i = \bigcap\limits_{i=1}^n I_i$
   - Le morphisme $\phi$ est surjectif.
     En particulier, on a l'isomorphisme d'anneaux :
     $$A / \left( \bigcap\limits_{i=1}^n I_i \right) \cong \prod\limits_{i=1}^n A/I_i$$

---

</details>

<br>

# 📚 Révisions pour le 22/10/2026

**3** Théorèmes

## 1. Inégalité de Taylor-Lagrange

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Analyse réelle
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $f \in \mathcal{C}^n([a, b], E)$ telle que $f^{(n)}$ soit dérivable sur $]a, b[$.
Alors :
$$\left\| f(b) - \sum_{k=0}^n \frac{f^{(k)}(a)}{k!} (b-a)^k \right\| \le \frac{(b-a)^{n+1}}{(n+1)!} \sup_{t \in ]a, b[} \|f^{(n+1)}(t)\|$$

---

</details>

## 2. Caractérisation d'un corps avec les idéaux

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Anneaux
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $A$ un anneau commutatif. Alors $A$ est un corps ssi les seuls idéaux de $A$ sont $\{0\}$ et $A$.

---

</details>

## 3. Formule de Cauchy

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Analyse complexe
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $U$ un ouvert étoilé autour de $z_0$ dans $\mathbb{C}$ et $f : U \to \mathbb{C}$ holomorphe. Alors :

- $f$ admet une primitive sur $U$ (donnée par $F(z) = \int_{[z_0, z]} f(w) dw$. Celle-ci s'annule en $z_0$. Cette intégrale ne dépend pas du chemin $C^1_{pm}$ entre $z_0$ et $z$ dans $U$)
- si $\gamma$ est un lacet $\mathcal{C}^1$ par morceaux et à valeurs dans $U$, alors $\int_{\gamma} f(z) dz = 0$
- si de plus $z \in U \setminus \text{Im}(\gamma)$, alors $f(z) \text{Ind}_{\gamma}(z) = \frac{1}{2i\pi} \int_{\gamma} \frac{f(w)}{w-z} dw$.

---

</details>

<br>

# 📚 Révisions pour le 24/10/2026

**5** Théorèmes

## 1. Sous-anneau

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Anneaux
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Une partie $S$ d'un anneau $A$ est un **sous-anneau** ssi :

- $(i)$ $(S, +)$ est un sous-groupe de $(A, +)$
- $(ii)$ $S$ est stable par $\times$
- $(iii)$ $1_A \in S$

---

</details>

## 2. Critère de Cauchy uniforme

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Fonctions vectorielles
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $X$ un ensemble et $(E, d)$ un espace métrique complet. On dit qu'une suite de fonctions $(f_n)_{n \in \mathbb{N}}$ de $X$ vers $E$ vérifie le critère de Cauchy uniforme sur $X$ si :
$$\forall \varepsilon > 0, \exists N \in \mathbb{N}, \forall p, q \ge N, \forall x \in X, d(f_p(x), f_q(x)) < \varepsilon$$
Une suite de fonctions $(f_n)_{n \in \mathbb{N}}$ converge uniformément sur $X$ vers une fonction $f : X \to E$ si et seulement si elle vérifie le critère de Cauchy uniforme sur $X$.

---

</details>

## 3. Image continue d'un compact

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Topologie
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $f : E \to F$ une application continue d'un espace métrique $E$ dans un espace métrique $F$.
Si $K$ est un sous-ensemble compact de $E$, alors son image $f(K)$ est un sous-ensemble compact de $F$.

---

</details>

## 4. Convergence normale d'une série de fonctions

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Fonctions vectorielles
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $X$ un ensemble et $(E, \|\cdot\|)$ un espace vectoriel normé. Soit $\sum f_n$ une série de fonctions de $X$ vers $E$. On dit que la série $\sum f_n$ converge normalement sur $X$ si chaque fonction $f_n$ est bornée sur $X$ et si la série numérique $\sum\limits_{n=0}^{\infty} \sup_{x \in X} \|f_n(x)\|$ converge.

---

</details>

## 5. Convergence uniforme d'une suite de fonctions

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Fonctions vectorielles
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $X$ un ensemble et $(E, d)$ un espace métrique. Soit $(f_n)_{n \in \mathbb{N}}$ une suite de fonctions de $X$ vers $E$. On dit que la suite $(f_n)$ converge uniformément vers une fonction $f : X \to E$ si :
$$\forall \varepsilon > 0, \exists N \in \mathbb{N}, \forall n \ge N, \forall x \in X, d(f_n(x), f(x)) < \varepsilon$$
Ceci est équivalent à dire que $\sup_{x \in X} d(f_n(x), f(x)) \xrightarrow[n \to \infty]{} 0$.

---

</details>

<br>

# 📚 Révisions pour le 26/10/2026

**1** Théorèmes

## 1. Lemme des noyaux

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Algèbre linéaire
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soient $E$ un espace vectoriel sur un corps $\mathbb{K}$ et $u \in \mathcal{L}(E)$ un endomorphisme de $E$. Soient $P_1, \dots, P_n \in \mathbb{K}[X]$ des polynômes deux à deux premiers entre eux. On note $P = \prod_{i=1}^n P_i$.
Alors :
$$\text{Ker}(P(u)) = \bigoplus_{i=1}^n \text{Ker}(P_i(u))$$
De plus, la projection sur $\text{Ker}(P_i(u))$ parallèlement à $\bigoplus_{j \neq i} \text{Ker}(P_j(u))$ est donnée par la restriction à $\text{Ker}(P(u))$ d'un polynôme en $u$.

---

</details>

<br>

# 📚 Révisions pour le 27/10/2026

**1** Théorèmes

## 1. Caractérisation du rang d'une matrice

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Algèbre linéaire
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $A \in \mathcal{M}_{m,n}(\mathbb{K})$. Le rang de $A$, noté $\operatorname{rg}(A)$, est caractérisé par les propriétés équivalentes suivantes :

1. $\operatorname{rg}(A)$ est la dimension de l'espace engendré par les colonnes de $A$ ; c'est aussi la dimension de l'espace engendré par ses lignes.
2. $\operatorname{rg}(A)$ est le nombre maximal de colonnes linéairement indépendantes de $A$ ; c'est aussi le nombre maximal de lignes linéairement indépendantes de $A$.
3. $\operatorname{rg}(A)$ est le plus grand entier $r$ tel que $A$ possède une sous-matrice carrée inversible de taille $r \times r$.

---

</details>

<br>

# 📚 Révisions pour le 02/11/2026

**4** Théorèmes

## 1. $(\mathcal{C}^0([a,b]), \|\cdot\|_\infty)$ est un espace de Banach

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Topologie
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Toute suite de Cauchy $(f_n)_{n \in \mathbb{N}}$ dans cet espace vérifie le critère de Cauchy uniforme, $\mathbb{R}$ est complet donc $(f_n)$ converge uniformément dans $\mathcal{C}^0([a,b])$

---

</details>

## 2. Théorème d'Ascoli-Arzelà

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Topologie
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

$\forall (f_n)_{n \in \mathbb{N}} \in \mathcal{C}^0([a,b])^\mathbb{N}$, si $(f_n)$ est une suite bornée et uniformément équicontinue sur $[a,b]$, alors $(f_n)$ admet une sous-suite convergente pour la convergence uniforme sur $[a,b]$.

Réciproquement, si $(f_n) \in \mathcal{C}^0([a,b])^\mathbb{N}$ converge uniformément vers $f \in \mathcal{C}^0([a,b])$, alors $(f_n)$ est bornée et uniformément équicontinue sur $[a,b]$.

---

</details>

## 3. Théorème de Weierstrass

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Topologie
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

$\forall f \in \mathcal{C}^0([a,b]), \exists (P_n)_{n \in \mathbb{N}}$ une suite de polynômes telle que $P_n \to f$ uniformément sur $[a,b]$

---

</details>

## 4. Partie relativement compacte et précompacte

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Topologie
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(X,d)$ un espace métrique. $A \subset X$ est relativement compacte ssi $\overline{A}$ est compact.

Soit $(X,d)$ un espace métrique. $A \subset X$ est précompacte ssi $\forall \epsilon > 0, \exists x_1, \ldots, x_n \in X$ tels que $A \subset \bigcup_{i=1}^n B(x_i, \epsilon)$.

Compact $\implies$ Relativement compact $\implies$ Précompact

De plus, $X$ est compact $\iff$ $X$ est précompact et complet.

---

</details>

<br>

# 📚 Révisions pour le 04/11/2026

**15** Théorèmes

## 1. Calcul du déterminant en développant par rapport à une ligne ou une colonne

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Algèbre linéaire
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

(i) $\forall i \in \{1, 2, \ldots, n\}$, $\det(A) = \sum_{j=1}^{n} a_{ij} C_{ij}$, où $C_{ij}$ est le cofacteur de $A$ d'indice $(i,j)$.

(ii) $\forall j \in \{1, 2, \ldots, n\}$, $\det(A) = \sum_{i=1}^{n} a_{ij} C_{ij}$, où $C_{ij}$ est le cofacteur de $A$ d'indice $(i,j)$.

$C_{ij} = (-1)^{i+j} \det(A_{ij})$, où $A_{ij}$ est la matrice obtenue en supprimant la $i$-ème ligne et la $j$-ème colonne de $A$.

---

</details>

## 2. Trace d'une classe de parties de E sur une partie X de E

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Intégration de Lebesgue
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $\mathcal{C}$ une classe de parties de $E$ et $X \subset E$. La trace de $\mathcal{C}$ sur $X$ est la classe de parties de $X$ définie par :
$$\mathcal{C}|_X = \{A \cap X : A \in \mathcal{C}\}$$

Si $\mathcal{A}$ est une tribu sur $E$, alors $\mathcal{A}|_X$ est une tribu sur $X$.

---

</details>

## 3. Tribu / $\sigma$-algèbre

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Intégration de Lebesgue
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Une tribu (ou $\sigma$-algèbre) $\mathcal{A}$ sur un ensemble $E$ est une classe de parties de $E$ qui satisfait les conditions suivantes :

(i) $\emptyset \in \mathcal{A}$,<br>
(ii) si $A \in \mathcal{A}$, alors $E \setminus A \in \mathcal{A}$,<br>
(iii) si $(A_n)_{n \in \mathbb{N}}$ est une suite d'éléments de $\mathcal{A}$, alors $\bigcup_{n \in \mathbb{N}} A_n \in \mathcal{A}$.<br>

$(E, \mathcal{A})$ est appelé un espace mesurable.

De plus, les propriétés suivantes sont vérifiées :

1. Si $A, B \in \mathcal{A}$, alors $A \setminus B$, $A \cap B$, $A \cup B$ et $A \triangle B \in \mathcal{A}$.
2. Si $(A_n)_{n \in \mathbb{N}}$ est une suite d'éléments de $\mathcal{A}$, alors $\bigcap_{n \in \mathbb{N}} A_n \in \mathcal{A}$.

---

</details>

## 4. Fonctions boréliennes

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Intégration de Lebesgue
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(E, d)$ et $(F, d')$ deux espaces métriques. Une application $f : E \to F$ est dite borélienne si elle est mesurable par rapport aux tribus boréliennes de $E$ et $F$, c'est-à-dire si pour tout ouvert $O \subset F$, on a $f^{-1}(O) \in \mathcal{B}(E)$.

De plus, si $f$ est continue, alors elle est borélienne.

---

</details>

## 5. Dénombrabilité

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Intégration de Lebesgue
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Un ensemble $E$ est dit dénombrable s'il existe une injection de $E$ dans $\mathbb{N} \iff$ il existe une surjection de $\mathbb{N}$ dans $E$.

---

</details>

## 6. Tribu réciproque et lemme de transport

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Intégration de Lebesgue
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(E, \mathcal{A})$ et $(F, \mathcal{B})$ deux espaces mesurables et $f : E \to F$ une application. La tribu réciproque de $\mathcal{B}$ par $f$ est la tribu sur $E$ définie par :
$$f^{-1}(\mathcal{B}) = \{f^{-1}(B) : B \in \mathcal{B}\}$$

### Lemme de transport

Soit $f : E \to F$ une application, et $\mathcal{C}$ une classe de parties de $F$. Alors $f^{-1}(\sigma(\mathcal{C})) = \sigma(f^{-1}(\mathcal{C}))$.

---

</details>

## 7. Intersection de tribus

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Intégration de Lebesgue
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

L'intersection d'une famille quelconque de tribus sur un ensemble $E$ est une tribu sur $E$.

---

</details>

## 8. Réunion dénombrable d'ensembles dénombrables

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Intégration de Lebesgue
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Une réunion dénombrable d'ensembles dénombrables est dénombrable.

---

</details>

## 9. Groupe spécial linéaire et générateurs

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Algèbre linéaire
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

$SL_n(\mathbb{K}) = \{ A \in \operatorname{GL}_n(\mathbb{K}) \mid \det(A) = 1 \} = \operatorname{ker}(\det : \operatorname{GL}_n(\mathbb{K}) \to \mathbb{K}^*)$.

$SL(E) = \{ f \in \mathcal{GL}(E) \mid \det(f) = 1 \} = \operatorname{ker}(\det : \mathcal{GL}(E) \to \mathbb{K}^*)$.

$SL(E) \lhd \mathcal{GL}(E)$ et $GL(E) / SL(E) \simeq \mathbb{K}^*$.

$SL_n(\mathbb{K})$ est engendré par les transvections $T_{ij}(\lambda) = I_n + \lambda E_{ij}$, où $i \neq j$ et $\lambda \in \mathbb{K}$.

De plus, le groupe dérivé $D(SL_n(\mathbb{K})) := [SL_n(\mathbb{K}), SL_n(\mathbb{K})] = SL_n(\mathbb{K})$.

Et enfin, le groupe dérivé $D(GL_n(\mathbb{K})) := [GL_n(\mathbb{K}), GL_n(\mathbb{K})] = SL_n(\mathbb{K})$.

---

</details>

## 10. Définition et formule de la comatrice

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Algèbre linéaire
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $A \in \operatorname{M}_n(\mathbb{K})$. $\operatorname{Com}(A) = (C_{ij})_{1 \leq i,j \leq n}$ où $C_{ij}$ est le cofacteur de $A$ d'indice $(i,j)$.

C'est à dire que $\operatorname{Com}(A)_{ij} = (-1)^{i+j} \det(A_{ij})$, où $A_{ij}$ est la matrice obtenue en supprimant la $i$-ème ligne et la $j$-ème colonne de $A$.

On a la formule suivante : $\det(A)I_n = A \cdot \operatorname{Com}(A)^T$ = $\operatorname{Com}(A)^T \cdot A$.

---

</details>

## 11. Tribu borélienne

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Intégration de Lebesgue
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(E, d)$ un espace métrique. La tribu borélienne sur $E$, notée $\mathcal{B}(E)$, est la tribu engendrée par les ouverts de $E$ :
$$\mathcal{B}(E) = \sigma(\{O \subset E : O \text{ ouvert}\})$$

Sur $\mathbb{R}$, la tribu borélienne est engendrée par les intervalles ouverts.

---

</details>

## 12. Fonctions mesurables

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Intégration de Lebesgue
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(E, \mathcal{A})$ et $(F, \mathcal{B})$ deux espaces mesurables. Une application $f : E \to F$ est dite mesurable si et seulement si pour tout $B \in \mathcal{B}$, on a $f^{-1}(B) \in \mathcal{A}$.

### Critère de mesurabilité

Soit $(E, \mathcal{A})$ et $(F, \sigma(\mathcal{C}))$ deux espaces mesurables, et $f : E \to F$ une application. Alors $f$ est mesurable si et seulement si pour tout $C \in \mathcal{C}$, on a $f^{-1}(C) \in \mathcal{A}$.

---

</details>

## 13. Classe de parties de E

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Intégration de Lebesgue
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Une classe $\mathcal{C}$ de parties de $E$ est une famille de parties de $E$, autrement dit $\mathcal{C} \subset \mathcal{P}(E)$.

---

</details>

## 14. Produit fini d'ensembles dénombrables

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Intégration de Lebesgue
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Un produit cartésien fini d'ensembles dénombrables est dénombrable.

---

</details>

## 15. Tribu engendrée par une classe de parties de E

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Intégration de Lebesgue
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

La tribu engendrée par une classe $\mathcal{C}$ de parties de $E$ est la plus petite tribu contenant $\mathcal{C}$, notée $\sigma(\mathcal{C})$.

$\sigma(\mathcal{C}) = \bigcap_{\mathcal{A} \text{ tribu sur } E, \mathcal{C} \subset \mathcal{A}} \mathcal{A}$

---

</details>

<br>

# 📚 Révisions pour le 08/11/2026

**8** Théorèmes

## 1. Formule de Bayes

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Probabilités
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(\varOmega,\mathcal{F},\mathbb{P})$ un espace de probabilité et $A,B \in \mathcal{F}$ des événements tels que $\mathbb{P}(A), \mathbb{P}(B) > 0$. Alors, on a :
$$\mathbb{P}(A \mid B) = \frac{\mathbb{P}(B \mid A) \mathbb{P}(A)}{\mathbb{P}(B)}$$

---

</details>

## 2. Formule des probabilités totales

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Probabilités
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(\varOmega,\mathcal{F},\mathbb{P})$ un espace de probabilité et $A_1, \ldots, A_n \in \mathcal{F}$ des événements tels que $A_i \cap A_j = \varnothing$ pour tout $i \neq j$, $\bigcup_{i=1}^{n} A_i = \varOmega$ et $\mathbb{P}(A_i) > 0$ pour tout $i$. Alors, pour tout événement $B \in \mathcal{F}$, on a :
$$\mathbb{P}(B) = \sum_{i=1}^{n} \mathbb{P}(B \mid A_i) \mathbb{P}(A_i)$$

---

</details>

## 3. Formule du crible

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Probabilités
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(\varOmega,\mathcal{F},\mathbb{P})$ un espace de probabilité et $A_1, \ldots, A_n \in \mathcal{F}$ des événements. Alors, on a :
$$\mathbb{P}\left(\bigcup_{i=1}^{n} A_i\right) = \sum_{i=1}^{n} \mathbb{P}(A_i) - \sum_{1 \leq i < j \leq n} \mathbb{P}(A_i \cap A_j) + \sum_{1 \leq i < j < k \leq n} \mathbb{P}(A_i \cap A_j \cap A_k) - \ldots + (-1)^{n+1} \mathbb{P}(A_1 \cap \ldots \cap A_n)$$
Autrement dit, on a :
$$\mathbb{P}\left(\bigcup_{i=1}^{n} A_i\right) = \sum_{k=1}^{n} (-1)^{k+1} \sum_{1 \leq i_1 < \ldots < i_k \leq n} \mathbb{P}(A_{i_1} \cap \ldots \cap A_{i_k})$$

---

</details>

## 4. Topologie

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Topologie
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $E$ un ensemble et $\mathcal{T} \subset \mathcal{P}(E)$ une famille de parties de $E$. $\mathcal{T}$ est une topologie sur $E$ si elle satisfait les conditions suivantes :

1. $\varnothing,E \in \mathcal{T}$
2. $\mathcal{T}$ est stable par intersection finie (ou simple)
3. $\mathcal{T}$ est stable par union quelconque

---

</details>

## 5. Croissance et décroissance séquentielle

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Probabilités
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(\varOmega,\mathcal{F},\mathbb{P})$ un espace de probabilité.

Soit $(A_n)_{n \in \mathbb{N}}$ une suite d'événements telle que $A_n \subset A_{n+1}$ pour tout $n \in \mathbb{N}$. Alors, on a :
$$\mathbb{P}\left(\bigcup_{n=1}^{\infty} A_n\right) = \lim_{n \to \infty} \mathbb{P}(A_n)$$

Soit $(A_n)_{n \in \mathbb{N}}$ une suite d'événements telle que $A_{n+1} \subset A_n$ pour tout $n \in \mathbb{N}$. Alors, on a :
$$\mathbb{P}\left(\bigcap_{n=1}^{\infty} A_n\right) = \lim_{n \to \infty} \mathbb{P}(A_n)$$

---

</details>

## 6. Espace de probabilité

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Probabilités
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(\varOmega,\mathcal{F},\mathbb{P})$ un espace mesuré. C'est un espace de probabilité si $\mathbb{P}(\varOmega) = 1$.

---

</details>

## 7. Topologie induite

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Topologie
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(E,\mathcal{T})$ un espace topologique et $A \subset E$. La topologie induite sur $A$ est la famille $\mathcal{T}_A = \{U \cap A \mid U \in \mathcal{T}\}$. On note $(A,\mathcal{T}_A)$ l'espace topologique induit.

---

</details>

## 8. Sous-$\sigma$-additivité

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Probabilités
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(\varOmega,\mathcal{F},\mathbb{P})$ un espace de probabilité et $(A_n)_{n \in \mathbb{N}}$ une suite d'événements. Alors, on a :
$$\mathbb{P}\left(\bigcup_{n=1}^{\infty} A_n\right) \leq \sum_{n=1}^{\infty} \mathbb{P}(A_n)$$

---

</details>

<br>

# 📚 Révisions pour le 10/11/2026

**5** Théorèmes

## 1. Mesure

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Intégration de Lebesgue
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(E, \mathcal{A})$ un espace mesurable. On dit que $\mu : \mathcal{A} \to [0, +\infty]$ est une mesure sur $(E, \mathcal{A})$ si elle satisfait les conditions suivantes :

1. $\mu(\emptyset) = 0$.
2. $\mu$ est $\sigma$-additive, c'est-à-dire que pour toute famille dénombrable $(A_n)_{n \in \mathbb{N}}$ d'ensembles disjoints de $\mathcal{A}$,

$$
\mu\left(\bigcup_{n=0}^{\infty} A_n\right) = \sum_{n=0}^{\infty} \mu(A_n).
$$

De plus, on dit que $\mu$ est finie si $\mu(E) < +\infty$ et $\sigma$-finie si $E$ peut être écrit comme une union dénombrable disjointe d'ensembles de mesure finie.

Enfin, une mesure est sous-$\sigma$-additive : pour toute famille dénombrable $(A_n)_{n \in \mathbb{N}}$ d'ensembles de $\mathcal{A}$,

$$
\mu\left(\bigcup_{n=0}^{\infty} A_n\right) \leq \sum_{n=0}^{\infty} \mu(A_n).
$$

---

</details>

## 2. Boules ouvertes, fermées, intérieur et adhérence

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Topologie
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(E, d)$ un espace métrique, $x \in E$ et $r > 0$. La boule ouverte de centre $x$ et de rayon $r$ est
$$B(x,r) = \{y \in E : d(x,y) < r\},$$
et la boule fermée est notée
$$B^f(x,r) = \{y \in E : d(x,y) \le r\}.$$
On a
$$B(x,r) \subseteq B^f(x,r), \qquad \overline{B(x,r)} \subseteq B^f(x,r), \qquad B(x,r) \subseteq \mathring{B^f(x,r)}.$$
Dans un espace métrique quelconque, ces inclusions peuvent être strictes. Par exemple, soit $E = \{a,b\}$ muni de la distance discrète $d(a,b)=1$, et prenons $r=1$. Alors
$$B(a,1)=\{a\}, \qquad B^f(a,1)=E.$$
Comme toute partie d'un espace métrique fini est ouverte et fermée, on obtient
$$\overline{B(a,1)}=\{a\} \subsetneq E=B^f(a,1),$$
et
$$B(a,1)=\{a\} \subsetneq E=\mathring{B^f(a,1)}.$$
Dans un espace vectoriel normé, les deux dernières inclusions sont des égalités : l'adhérence de la boule ouverte est la boule fermée et l'intérieur de la boule fermée est la boule ouverte.

---

</details>

## 3. Théorème de la limite monotone

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Intégration de Lebesgue
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(E, \mathcal{A}, \mu)$ un espace mesuré. Soit $(A_n)_{n \in \mathbb{N}}$ une suite de $\mathcal{A}$.

Si $(A_n)_{n \in \mathbb{N}}$ est croissante, c'est-à-dire que $A_n \subseteq A_{n+1}$ pour tout $n \in \mathbb{N}$, alors :

$$
\mu\left(\bigcup_{n=0}^{\infty} A_n\right) = \lim_{n \to \infty} \mu(A_n).
$$

Si $(A_n)_{n \in \mathbb{N}}$ est décroissante, c'est-à-dire que $A_n \supseteq A_{n+1}$ pour tout $n \in \mathbb{N}$, et si $\mu(A_N) < +\infty$ APCR, alors :

$$
\mu\left(\bigcap_{n=0}^{\infty} A_n\right) = \lim_{n \to \infty} \mu(A_n).
$$

---

</details>

## 4. Pivot de Gauss

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Algèbre linéaire
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Le pivot de Gauss consiste à transformer une matrice par opérations élémentaires sur les lignes OU sur les colonnes, mais il faut choisir l'un des deux et s'y tenir. Les opérations élémentaires sont :

1. échanger deux lignes
2. multiplier une ligne par un scalaire non nul
3. ajouter à une ligne un multiple d'une autre.

---

### Calcul du rang

On choisit un pivot non nul et on annule les coefficients situés en dessous. Si le pivot est nul, on échange la ligne avec une ligne située plus bas. Le rang est alors le nombre de lignes non nulles de la forme échelonnée.

Par exemple, pour le système

$$
\begin{cases}
x+y+z=6,\\
2x-y+z=3,\\
x+2y-z=2,
\end{cases}
$$

la matrice augmentée, dont la dernière colonne contient le second membre, se réduit ainsi :

$$
\left(\begin{array}{ccc|c}
1 & 1 & 1 & 6\\
2 & -1 & 1 & 3\\
1 & 2 & -1 & 2
\end{array}\right)
\xrightarrow{\substack{L_2\leftarrow L_2-2L_1\\L_3\leftarrow L_3-L_1}}
\left(\begin{array}{ccc|c}
1 & 1 & 1 & 6\\
0 & -3 & -1 & -9\\
0 & 1 & -2 & -4
\end{array}\right)
\xrightarrow{L_3\leftarrow 3L_3+L_2}
\left(\begin{array}{ccc|c}
1 & 1 & 1 & 6\\
0 & -3 & -1 & -9\\
0 & 0 & -7 & -21
\end{array}\right).
$$

La solution est donc $(1, 2, 3)$.

---

### Bases du noyau et de l'image

Considérons la matrice $3\times3$

$$
A=\begin{pmatrix} 1 & 2 & 3 \\ 2 & 4 & 6 \\ 3 & 6 & 9 \end{pmatrix}
\quad\text{et l'application } f(X)=AX.
$$

La réduction donne

$$
\begin{pmatrix} 1 & 2 & 3 \\ 2 & 4 & 6 \\ 3 & 6 & 9 \end{pmatrix}
\xrightarrow{\substack{L_2\leftarrow L_2-2L_1\\L_3\leftarrow L_3-3L_1}}
\begin{pmatrix} 1 & 2 & 3 \\ 0 & 0 & 0 \\ 0 & 0 & 0 \end{pmatrix}.
$$

Pour trouver le noyau, on résout $AX=0$ avec $X=(x,y,z)$. Il reste l'équation

$$
x+2y+3z=0.
$$

Les variables $y$ et $z$ sont libres. En posant $y=s$ et $z=t$, on obtient $x=-2s-3t$, donc

$$
X=\begin{pmatrix}x\\y\\z\end{pmatrix}
 =s\begin{pmatrix}-2\\1\\0\end{pmatrix}
 +t\begin{pmatrix}-3\\0\\1\end{pmatrix},
\quad\text{donc}\quad
\ker(f)=\operatorname{Vect}\left\{\begin{pmatrix}-2\\1\\0\end{pmatrix},\begin{pmatrix}-3\\0\\1\end{pmatrix}\right\}.
$$

La seule colonne pivot est la première. Une base de l'image est donc donnée par la première colonne de la matrice initiale :

$$
\operatorname{Im}(f)=\operatorname{Vect}\left\{\begin{pmatrix}1\\2\\3\end{pmatrix}\right\}.
$$

> **Principe général** : Les opérations sur les lignes conservent les relations de dépendance linéaire entre les colonnes. Pour obtenir une base de $\text{Im}(A)$, on peut choisir n'importe quelle famille d'indices de colonnes qui forment une base de l'image de la matrice **échelonnée**, et extraire les colonnes correspondantes dans la matrice **initiale**.
>
> *Exemple* : Si la forme échelonnée est $U = \begin{pmatrix} 1 & 2 & 0 \\ 0 & 0 & 1 \\ 0 & 0 & 0 \end{pmatrix}$, les colonnes 1 et 3 sont les colonnes pivots (base évidente), mais les colonnes 2 et 3 sont également libres dans $U$. On peut donc aussi former une base de $\text{Im}(A)$ en prenant les colonnes 2 et 3 de la matrice $A$ d'origine.

---

### Calcul d'un inverse

Chaque opération élémentaire revient à multiplier à gauche par une matrice élémentaire inversible. Ainsi, en partant de $(A\mid I_n)$, une suite d'opérations donne

$$
(A\mid I_n)\longmapsto(PA\mid P),
$$

Si la partie gauche devient $I_n$, alors $P=A^{-1}$ : on lit l'inverse à droite.

Par exemple, $L_2\leftarrow L_2-3L_1$ correspond à la matrice élémentaire inversible

$$
E=\begin{pmatrix} 1 & 0 & 0 \\ -3 & 1 & 0 \\ 0 & 0 & 1 \end{pmatrix},
\qquad
E^{-1}=\begin{pmatrix} 1 & 0 & 0 \\ 3 & 1 & 0 \\ 0 & 0 & 1 \end{pmatrix}.
$$

L'inverse correspond à l'opération réciproque $L_2\leftarrow L_2+3L_1$.

Exemple en dimension $3$ : considérons

$$
B=\begin{pmatrix} 1 & 1 & 0 \\ 0 & 1 & 1 \\ 0 & 0 & 1 \end{pmatrix}.
$$

La méthode de Gauss-Jordan donne :

$$
\left(\begin{array}{ccc|ccc}
1 & 1 & 0 & 1 & 0 & 0\\
0 & 1 & 1 & 0 & 1 & 0\\
0 & 0 & 1 & 0 & 0 & 1
\end{array}\right)
\xrightarrow{L_2\leftarrow L_2-L_3}
\left(\begin{array}{ccc|ccc}
1 & 1 & 0 & 1 & 0 & 0\\
0 & 1 & 0 & 0 & 1 & -1\\
0 & 0 & 1 & 0 & 0 & 1
\end{array}\right)
\xrightarrow{L_1\leftarrow L_1-L_2}
\left(\begin{array}{ccc|ccc}
1 & 0 & 0 & 1 & -1 & 1\\
0 & 1 & 0 & 0 & 1 & -1\\
0 & 0 & 1 & 0 & 0 & 1
\end{array}\right).
$$

Ainsi,

$$
B^{-1}=\begin{pmatrix} 1 & -1 & 1 \\ 0 & 1 & -1 \\ 0 & 0 & 1 \end{pmatrix}.
$$

---

### Exercice

Soit $A$ la matrice définie par

$$
A = \begin{pmatrix}
1 & 10 & 3 & 1 \\
2 & 5 & 1 & -3 \\
-1 & -1 & 0 & 2
\end{pmatrix}.
$$

Calculer le rang de $A$, déterminer une base de son image et une base de son noyau.

<details>
<summary>Solution</summary>

---

- $\operatorname{rg}(A)=2$ ;
- une base de $\operatorname{Im}(A)$ est formée par les deux premières colonnes :
  $$\big((1,2,-1),(10,5,-1)\big)$$
- une base de $\ker(A)$ est :
  $$\big((1,-1,3,0),(7,-1,0,3)\big).$$

</details>

---

</details>

## 5. Structure de l'ensemble des fonctions mesurables à valeurs dans $(\mathbb{K},\mathcal{B}(\mathbb{K}))$

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Intégration de Lebesgue
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

L'ensemble des fonctions mesurables à valeurs dans $\mathbb{K} = \mathbb{R}$ ou $\mathbb{C}$ sur un espace mesurable $(E, \mathcal{A})$ est une algèbre, munie des lois de composition internes $+$ et $\cdot$ définies par :

$$
(f + g)(x) = f(x) + g(x) \quad \text{et} \quad (f \cdot g)(x) = f(x) \cdot g(x)
$$

pour toutes fonctions $f$ et $g$ mesurables et tout $x \in E$.

et de la loi de composition externe définie par :

$$
(\alpha \cdot f)(x) = \alpha \cdot f(x)
$$

De plus, si $f$ et $g$ sont à valeurs dans $\overline{\mathbb{R}}$ ou $\mathbb{C}$ et mesurables, alors $f^+$, $f^-$, $|f|$, $\max(f,g)$ et $\min(f,g)$ sont mesurables.

Si $f_n$ est une suite de fonctions mesurables à valeurs dans $\overline{\mathbb{R}}$, alors $\sup f_n$, $\inf f_n$, $\limsup f_n$ et $\liminf f_n$ sont mesurables. Si de plus $f_n$ converge simplement vers une fonction $f$, alors $f$ est mesurable.

---

</details>

<br>

# 📚 Révisions pour le 11/11/2026

**1** Théorèmes

## 1. Norme

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Topologie
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $E$ un espace vectoriel sur $\mathbb{K}$. Une norme sur $E$ est une application $\|\cdot\| : E \to \mathbb{R}_+$ vérifiant :

1. Séparation : $\|x\| = 0 \iff x = 0$
2. Homogénéité : $\|\lambda x\| = |\lambda| \|x\|$
3. Inégalité triangulaire : $\|x+y\| \le \|x\| + \|y\|$

**Exemple** : Norme $L^p$ sur $\mathbb{K}^n$ :<br>
Pour $p \ge 1$, on définit la norme $\|x\|_p = \left( \sum\limits_{i=1}^n |x_i|^p \right)^{1/p}$ pour tout $x = (x_1, \dots, x_n) \in \mathbb{K}^n$.

<details>
<summary>Idée de preuve</summary>

---

L'inégalité triangulaire $\|x+y\|_p \le \|x\|_p + \|y\|_p$ peut se démontrer en utilisant la convexité de la fonction $t \mapsto t^p$ sur $\mathbb{R}_+$, dans un premier temps sur des vecteurs normalisés, puis en utilisant l'homogénéité de la norme pour le cas général.

</details>


---

</details>

<br>

# 📚 Révisions pour le 12/11/2026

**14** Théorèmes

## 1. Lemmes de Borel-Cantelli

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Probabilités
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(\Omega, \mathcal{F}, \mathbb{P})$ un espace de probabilité. Soit $(A_n)_{n \in \mathbb{N}}$ une suite d'événements.

On définit l'événement $A^*$ : "une infinité de $A_n$ se produisent" par :
$$A^* := \limsup_{n \to +\infty} A_n := \bigcap_{n \in \mathbb{N}} \bigcup_{k \geq n} A_k.$$
Le terme limsup peut être interprété de la manière suivante :
$$\mathbf{1}_{A^*} = \limsup_{n \to +\infty} \mathbf{1}_{A_n}.$$

Si $\sum_{n \in \mathbb{N}} \mathbb{P}(A_n) < +\infty$, alors $\mathbb{P}(\limsup_{n \to +\infty} A_n) = 0$.

Si $\sum_{n \in \mathbb{N}} \mathbb{P}(A_n) = +\infty$ et que les événements $(A_n)_{n \in \mathbb{N}}$ sont mutuellement indépendants sous $\mathbb{P}$, alors $\mathbb{P}(\limsup_{n \to +\infty} A_n) = 1$.

---

</details>

## 2. Loi du 0-1 de Kolmogorov

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Probabilités
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(\Omega, \mathcal{F}, \mathbb{P})$ un espace de probabilité. Soit $(\mathcal{G}_n)_{n \in \mathbb{N}}$ une suite de sous-tribus mutuellement indépendantes sous $\mathbb{P}$ de $\mathcal{F}$. Alors la tribu asymptotique $\mathcal{G}_\infty$ est $\mathbb{P}$-triviale.

---

</details>

## 3. Tribu asymptotique

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Probabilités
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(\Omega, \mathcal{F}, \mathbb{P})$ un espace de probabilité. Soit $(\mathcal{G}_n)_{n \in \mathbb{N}}$ une suite de sous-tribus de $\mathcal{F}$. On définit la tribu asymptotique $(\mathcal{G}_\infty)_{n \in \mathbb{N}}$ par :

$$\mathcal{G}_\infty = \bigcap_{n \in \mathbb{N}} \sigma(\bigcup_{k \geq n} \mathcal{G}_k).$$

---

</details>

## 4. Adhérence d'un connexe

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Topologie
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $E$ un espace métrique et $A$ une partie connexe de $E$.
Si $B$ est une partie telle que $A \subseteq B \subseteq \bar{A}$, alors $B$ est connexe. En particulier, l'adhérence $\bar{A}$ d'un connexe est connexe.

---

</details>

## 5. Bon ordre

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Divers
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Un ordre sur un ensemble $E$ est dit **bon** si toute partie non vide de $E$ possède un minimum.

---

</details>

## 6. Indépendance de classes d'événements

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Probabilités
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(\Omega, \mathcal{F}, \mathbb{P})$ un espace de probabilité. Soit $(\mathcal{C}_i)_{i \in I}$ une famille de classes d'événements ($\mathcal{C}_i \subset \mathcal{F}$ pour tout $i \in I$).

On dit que les classes d'événements $(\mathcal{C}_i)_{i \in I}$ sont mutuellement indépendantes sous $\mathbb{P}$ si pour tout $n \in \mathbb{N}^*$, pour tout $i_1, \dots, i_n \in I$ distincts, pour tout $A_1 \in \mathcal{C}_{i_1}, \dots, A_n \in \mathcal{C}_{i_n}$, on a :
$$\mathbb{P}(A_1 \cap \dots \cap A_n) = \mathbb{P}(A_1) \cdots \mathbb{P}(A_n).$$

Si de plus $I = \{1, \dots, n\}$ et pour tout $i \in I$, $\Omega \in \mathcal{C}_i$, alors la condition suivante suffit pour que les classes d'événements $(\mathcal{C}_i)_{i \in I}$ soient mutuellement indépendantes sous $\mathbb{P}$ :
$$\forall (A_1, \dots, A_n) \in \mathcal{C}_1 \times \dots \times \mathcal{C}_n, \quad \mathbb{P}(A_1 \cap \dots \cap A_n) = \mathbb{P}(A_1) \cdots \mathbb{P}(A_n).$$

---

</details>

## 7. Sous-tribu $\mathcal{P}$-triviale

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Probabilités
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(\Omega, \mathcal{F}, \mathbb{P})$ un espace de probabilité. Soit $\mathcal{P} \subset \mathcal{F}$ une sous-tribu de $\mathcal{F}$. On dit que $\mathcal{P}$ est $\mathbb{P}$-triviale si pour tout $A \in \mathcal{P}$, $\mathbb{P}(A) = 0$ ou $\mathbb{P}(A) = 1$.

---

</details>

## 8. Éléments associés, irréductibles, nilpotents d'un anneau

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Anneaux
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

- **Élément associé** : $a, b \in A$ sont associés s'il existe $u \in A^\times$ tel que $a = ub$.
- **Élément irréductible** : $p \in A \setminus A^\times$ est irréductible si ses seuls diviseurs sont les éléments inversibles et les associés de $p$ (i.e. $p=ab \implies a \in A^\times$ ou $b \in A^\times$).
- **Élément nilpotent** : $x \in A$ est nilpotent s'il existe $n \in \mathbb{N}^*$ tel que $x^n = 0$.

Un anneau est dit **réduit** si seul $0$ est nilpotent.

---

</details>

## 9. Indépendance par paquets

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Probabilités
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(\Omega, \mathcal{F}, \mathbb{P})$ un espace de probabilité. Soit $(\mathcal{F}_i)_{i \in I}$ une famille de sous-tribus de $\mathcal{F}$. Soit $(I_j)_{j \in J}$ une partition de $I$.

Si les sous-tribus $(\mathcal{F}_i)_{i \in I}$ sont mutuellement indépendantes sous $\mathbb{P}$, alors les sous-tribus $(\mathcal{F}_{I_j})_{j \in J}$ sont mutuellement indépendantes sous $\mathbb{P}$, où pour tout $j \in J$, $\mathcal{F}_{I_j} = \sigma(\mathcal{F}_i : i \in I_j) = \sigma(\bigcup_{i \in I_j} \mathcal{F}_i)$.

---

</details>

## 10. Théorème de dérivation terme à terme d'une série de fonctions

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Fonctions vectorielles
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $I$ un intervalle de $\mathbb{R}$ et $(E, \|\cdot\|)$ un espace de Banach (espace vectoriel normé complet). Soit $\sum f_n$ une série de fonctions de classe $\mathcal{C}^1$ de $I$ vers $E$. Supposons que :

1. Il existe un point $x_0 \in I$ tel que la série numérique $\sum\limits_{n=0}^{\infty} f_n(x_0)$ converge dans $E$.
2. La série des dérivées $\sum f_n'$ converge uniformément sur tout segment de $I$ vers une fonction $g : I \to E$.

Alors :

- La série $\sum f_n$ converge uniformément sur tout segment de $I$ vers une fonction $S : I \to E$.
- La fonction $S$ est de classe $\mathcal{C}^1$ sur $I$ et sa dérivée est $S' = \sum\limits_{n=0}^\infty f_n' = g$.

---

</details>

## 11. Indépendance des $pi$-systèmes $\implies$ indépendance des tribus engendrées

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Probabilités
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(\Omega, \mathcal{F}, \mathbb{P})$ un espace de probabilité. Soit $(\mathcal{P}_i)_{i \in I}$ une famille de $\pi$-systèmes de $\mathcal{F}$. Soit $(\mathcal{F}_i)_{i \in I}$ la famille des tribus engendrées par les $\pi$-systèmes $(\mathcal{P}_i)_{i \in I}$, c'est-à-dire pour tout $i \in I$, $\mathcal{F}_i = \sigma(\mathcal{P}_i)$.

Si les $\pi$-systèmes $(\mathcal{P}_i)_{i \in I}$ sont mutuellement indépendants sous $\mathbb{P}$, alors les tribus $(\mathcal{F}_i)_{i \in I}$ sont mutuellement indépendantes sous $\mathbb{P}$.

---

</details>

## 12. Théorème du point fixe de Banach-Picard

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Analyse réelle
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(E, d)$ un espace métrique complet non vide. Soit $f : E \to E$ une application contractante, c'est-à-dire qu'il existe $k \in [0, 1[$ tel que :
$$\forall x, y \in E, d(f(x), f(y)) \le k d(x, y)$$
Alors :

1. $f$ admet un unique point fixe $x^* \in E$ (tel que $f(x^*) = x^*$).
2. Pour tout point de départ $u_0 \in E$, la suite $(u_n)_{n \in \mathbb{N}}$ définie par $u_{n+1} = f(u_n)$ converge vers $x^*$.
3. On a l'estimation de la vitesse de convergence suivante : $d(u_n, x^*) \le \frac{k^n}{1-k} d(u_1, u_0)$.

---

</details>

## 13. Indépendance d'événements $\implies$ indépendance des tribus engendrées

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Probabilités
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(\Omega, \mathcal{F}, \mathbb{P})$ un espace de probabilité. Soit $(A_i)_{i \in I}$ une famille d'événements. Les deux propositions suivantes sont équivalentes :

1. Les événements $(A_i)_{i \in I}$ sont mutuellement indépendants sous $\mathbb{P}$.
2. Les tribus $(\sigma(A_i))_{i \in I}$ sont mutuellement indépendantes sous $\mathbb{P}$.

---

</details>

## 14. Polynômes de Tchebychev

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Divers
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Pour tout $n \in \mathbb{N}$, on définit le polynôme de Tchebychev de degré $n$ de première espèce par la relation suivante :
$$T_n(\cos \theta) = \cos(n\theta)$$

On a la relation de récurrence suivante :
$$T_0(x) = 1, \quad T_1(x) = x, \quad T_{n+1}(x) = 2xT_n(x) - T_{n-1}(x) \quad \text{pour } n \ge 1$$

De plus, pour tout $x \in \mathbb{R}$, $T_n(-x) = (-1)^n T_n(x)$, ce qui montre que $T_n$ est pair si $n$ est pair et impair si $n$ est impair.

Enfin, pour $n, m \in \mathbb{N}$, on a la relation suivante :
$$T_n(T_m(x)) = T_{nm}(x)$$

---

</details>

<br>

# 📚 Révisions pour le 13/11/2026

**4** Théorèmes

## 1. Tribu = $\pi$-système + classe monotone

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Probabilités
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Une classe de parties d'un ensemble $E$ qui est à la fois un $\pi$-système et une classe monotone est une tribu sur $E$.

---

</details>

## 2. Primitives de $\frac{1}{cos^2(x)}$, $\frac{1}{sin^2(x)}$, $\frac{1}{cos(x)}$, $\frac{1}{sin(x)}$, $\frac{1}{\sqrt{1-x^2}}$

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Analyse réelle
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

On a les primitives suivantes :

- $\int \frac{dx}{\cos^2(x)} = \tan(x) + C$
- $\int \frac{dx}{\sin^2(x)} = -\cot(x) + C$
- $\int \frac{dx}{\cos(x)} = \frac{1}{2}\ln|\frac{1+\sin(x)}{1-\sin(x)}| + C$
- $\int \frac{dx}{\sin(x)} = \ln|\tan(\frac{x}{2})| + C$
- $\int \frac{dx}{\sqrt{1-x^2}} = \arcsin(x) + C$ = $-\arccos(x) + C$

---

</details>

## 3. Théorème de la classe monotone

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Probabilités
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $E$ un ensemble, $P$ un $\pi$-système de parties de $E$ et $\mathcal{M}$ une classe monotone de parties de $E$ contenant $P$. Alors la tribu engendrée par $P$ est incluse dans $\mathcal{M}$, c'est-à-dire $\sigma(P) \subset \mathcal{M}$.

---

</details>

## 4. Règles de bioche

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Analyse réelle
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Pour calculer une intégrale trigonométrique, on peut utiliser les règles de bioche. Ces règles permettent de savoir quel changement de variable utiliser pour simplifier l'intégrale en fonction de la parité et de la périodicité de la fonction à intégrer.

On se donne l'intégrale $\int f(x) dx$ avec $f$ une fonction trigonométrique. On note $F(x) = \int f(x) dx$ une primitive de $f$.

- Si la transformation $x \mapsto -x$ laisse $f(x)dx$ inchangée, alors on peut utiliser le changement de variable $u = \cos(x)$ pour simplifier l'intégrale.
- Si la transformation $x \mapsto \pi - x$ laisse $f(x)dx$ inchangée, alors on peut utiliser le changement de variable $u = \sin(x)$ pour simplifier l'intégrale.
- Si la transformation $x \mapsto \pi + x$ laisse $f(x)dx$ inchangée, alors on peut utiliser le changement de variable $u = \tan(x)$ pour simplifier l'intégrale.
- Sinon, on peut utiliser le changement de variable $u = \tan(\frac{x}{2})$ pour simplifier l'intégrale.

Dans ce dernier cas, on a les relations suivantes :
$$\sin(x) = \frac{2u}{1+u^2}, \quad \cos(x) = \frac{1-u^2}{1+u^2}, \quad dx = \frac{2du}{1+u^2}.$$

---

</details>

<br>

# 📚 Révisions pour le 14/11/2026

**5** Théorèmes

## 1. Formule de Grassmann

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Algèbre linéaire
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soient $E$ un espace vectoriel et $F, G$ deux sous-espaces vectoriels de $E$. Alors :
$$\dim(F + G) = \dim(F) + \dim(G) - \dim(F \cap G)$$

---

</details>

## 2. Endomorphismes qui commutent, sous-espaces stables

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Algèbre linéaire
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soient $u, v \in \mathcal{L}(E)$ deux endomorphismes d'un espace vectoriel $E$ tels que $u \circ v = v \circ u$.

Alors les sous-espaces propres de $u$, $\text{Ker}(u)$ et $\text{Im}(u)$ sont stables par $v$.

---

</details>

## 3. Théorème d'intégration d'une suite de fonctions

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Fonctions vectorielles
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $I$ un intervalle de $\mathbb{R}$ et $(E, \|\cdot\|)$ un espace vectoriel normé. Soit $(f_n)_{n \in \mathbb{N}}$ une suite de fonctions continues de $I$ vers $E$. Si la suite $(f_n)$ converge uniformément sur tout segment de $I$ vers une fonction $f$ :

Alors :

1. $f$ est continue
2. $\forall x_0 \in I$, la suite des primitives $(F_n)$ définies par $F_n(x) = \int_{x_0}^x f_n(t) dt$ converge simplement et uniformément sur tout segment de $I$ vers la fonction $F : x \mapsto \int_{x_0}^x f(t) dt$.

On a notamment pour tout $[a, b] \subseteq I$ :
$$\int_a^b f_n(t) dt \xrightarrow[n \to \infty]{} \int_a^b f(t) dt$$

---

</details>

## 4. Valeurs d'adhérence et caractérisations

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Topologie
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(x_n)_{n \in \mathbb{N}}$ une suite d'éléments d'un espace métrique $(E, d)$. Un point $l \in E$ est une valeur d'adhérence de la suite $(x_n)$ si :
$$\forall \varepsilon > 0, \quad \{n \in \mathbb{N} : x_n \in B(l, \varepsilon)\} \text{ est infini}$$

**Caractérisation par les ensembles de restes** :
$$\text{Adh}(x_n) = \bigcap\limits_{n \in \mathbb{N}} \overline{\{x_m : m \ge n\}} \text{ est donc fermé}$$

**Caractérisation séquentielle** :
$$l \in \text{Adh}(x_n) \iff \exists \varphi \text{ extractrice telle que } x_{\varphi(n)} \to l$$

---

</details>

## 5. Continuité et caractérisations

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Topologie
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soient $(E, d_E)$ et $(F, d_F)$ deux espaces métriques. Soit $f : E \to F$ une application, $x \in E$. Alors les assertions suivantes sont équivalentes :

1. $f$ est continue en $x$.
2. Pour tout $\varepsilon > 0$, il existe $\delta > 0$ tel que $f(B(x, \delta)) \subseteq B(f(x), \varepsilon)$.
3. Pour toute suite $(x_n)_{n \in \mathbb{N}}$ de $E$ convergeant vers $x$, la suite $(f(x_n))_{n \in \mathbb{N}}$ converge vers $f(x)$.

On dit que $f$ est continue sur $E$ ssi :

1. $f$ est continue en tout point de $E$.
2. Pour tout ouvert $O$ de $F$, $f^{-1}(O)$ est un ouvert de $E$.
3. Pour tout fermé $C$ de $F$, $f^{-1}(C)$ est un fermé de $E$.

---

</details>

<br>

# 📚 Révisions pour le 15/11/2026

**10** Théorèmes

## 1. Formule de Taylor-Young

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Analyse réelle
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $f \in \mathcal{C}^n(I, E)$ où $E$ est un espace vectoriel normé de dimension finie. Soit $a \in I$.

Alors, au voisinage de $h=0$ tel que $a+h \in I$ :
$$f(a+h) = \sum_{k=0}^n \frac{f^{(k)}(a)}{k!} h^k + o(h^n)$$

---

</details>

## 2. Théorème d'intégration terme à terme d'une série de fonctions

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Fonctions vectorielles
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $I$ un intervalle de $\mathbb{R}$ et $(E, \|\cdot\|)$ un espace vectoriel normé. Soit $\sum f_n$ une série de fonctions continues de $I$ vers $E$. On suppose que la série $\sum f_n$ converge uniformément sur tout segment de $I$ vers une fonction $S : I \to E$.

Alors $S$ est continue sur $I$, et pour tout $x_0 \in I$, la suite des sommes partielles des primitives $(\sum\limits_{k=0}^n \int_{x_0}^x f_k(t) dt)_{n \in \mathbb{N}}$ converge simplement et uniformément sur tout segment de $I$ vers la fonction $x \mapsto \int_{x_0}^x S(t) dt$.

On a notamment pour tout $[a, b] \subseteq I$ :
$$\int_a^b \left( \sum\limits_{n=0}^\infty f_n(t) \right) dt = \sum\limits_{n=0}^\infty \int_a^b f_n(t) dt$$

---

</details>

## 3. Suite de Cauchy

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Topologie
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(E, d)$ un espace métrique. Une suite $(u_n)_{n \in \mathbb{N}}$ d'éléments de $E$ est dite de Cauchy si :
$$\forall \varepsilon > 0, \exists N \in \mathbb{N}, \forall p, q \ge N, d(u_p, u_q) < \varepsilon$$

---

</details>

## 4. Élément irréductible, Idéal premier, maximal et propriétés

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Anneaux
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $A$ un anneau commutatif unitaire. Soit $p \in A \setminus \{0\}$, $I$ un idéal de $A$.

1. $p$ est **irréductible** si $p \notin A^\times$ et si $p = ab$ avec $a, b \in A$, alors $a \in A^\times$ ou $b \in A^\times$.
2. $I$ est **premier** si $A/I$ est un anneau intègre.
3. $I$ est **maximal** si $A/I$ est un corps.

De plus, on a les caractérisations suivantes :
1. $I$ est **premier** si et seulement si $I \neq A$ et : $\forall a, b \in A, ab \in I \implies a \in I$ ou $b \in I$.
2. $I$ est **maximal** si et seulement si $I \neq A$ et les seuls idéaux contenant $I$ sont $I$ et $A$.

_Propriétés_ :

- Tout idéal maximal est premier.
- Si $A$ est intègre, pour $p \in A \setminus \{0\}$, si $(p)$ est premier, alors $p$ est irréductible.
- Si $A$ est principal, pour $p \in A \setminus \{0\}$, les trois propositions suivantes sont équivalentes :
  - $p$ est irréductible
  - $(p)$ est premier
  - $(p)$ est maximal.

<details>
<summary>Contre-exemples d'élément p irréductible mais (p) non premier</summary>

---

### Exemple 1 : $A = \mathbb{Z}[i\sqrt{5}]$, $p = 1 + i\sqrt{5}$ ou $2$.
En effet, $1 + i\sqrt{5}$ est irréductible mais $(1 + i\sqrt{5})$ n'est pas premier car $2 \cdot 3 = 6 = (1 + i\sqrt{5})(1 - i\sqrt{5})$ mais $2, 3 \notin (p)$.<br>
Ou alors, $2$ est irréductible mais $(2)$ n'est pas premier car $2 \cdot 3 = 6 = (1 + i\sqrt{5})(1 - i\sqrt{5})$ mais $(1+i\sqrt{5}), (1-i\sqrt{5}) \notin (2)$.

### Exemple 2 : $A = \mathbb{Z}[X^2, X^3]$, $p = X^2$.
En effet, $X^2$ est irréductible mais $(X^2)$ n'est pas premier car $X^3 \cdot X^3 = X^6 = X^2 \cdot X^4$ mais $X^3 \notin (X^2)$.

</details>

---

</details>

## 5. Lemme d'Euclide

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Anneaux
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $A$ un anneau principal. Soit $p \in A$ un élément irréductible. Soient $a, b \in A$.
Si $p | ab$, alors $p | a$ ou $p | b$.

---

</details>

## 6. Théorème de la double limite pour les séries de fonctions

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Fonctions vectorielles
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(E,d)$ un espace métrique et $(F, \|\cdot\|)$ un espace de Banach (espace vectoriel normé complet). Soit $a$ un point adhérent à $E$ (avec $a \in \overline{\mathbb{R}}$ si $E = \mathbb{R}$). Soit $\sum f_n$ une série de fonctions de $E$ vers $F$.
Supposons que :

1. Pour tout $n \in \mathbb{N}$, $f_n(x) \xrightarrow[x \to a]{} \lambda_n$ existe dans $F$.
2. La série de fonctions $\sum f_n$ converge uniformément sur $E$ vers une fonction $S : E \to F$.

Alors :

- La série numérique $\sum\limits_{n \in \mathbb{N}} \lambda_n$ converge vers une limite $\lambda \in F$.
- La fonction $S$ admet une limite en $a$ qui est égale à $\lambda$.

On a alors l'égalité : $\sum\limits_{n=0}^\infty f_n(x) \xrightarrow[x \to a]{} \sum\limits_{n=0}^\infty \lambda_n$.

---

</details>

## 7. Convergence absolue d'une série de fonctions

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Fonctions vectorielles
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $X$ un ensemble et $(E, \|\cdot\|)$ un espace vectoriel normé. Soit $\sum f_n$ une série de fonctions de $X$ vers $E$. On dit que la série $\sum f_n$ converge absolument si pour tout $x \in X$, la série numérique $\sum\limits_{n=0}^{\infty} \|f_n(x)\|$ converge.

---

</details>

## 8. Idéal principal / Anneau principal

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Anneaux
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Un idéal $I$ d'un anneau $A$ est dit **principal** s'il existe un élément $a \in A$ tel que $I = (a) = \{ax : x \in A\}$.

Un anneau unitaire commutatif intègre $A$ est dit **principal** si tout idéal de $A$ est principal.

---

</details>

## 9. Théorème de convergence dominée

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Intégration de Lebesgue
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(E, \mathcal{A}, \mu)$ un espace mesuré et $(f_n)_{n \in \mathbb{N}} : E \to \mathbb{C}$ mesurables.

Supposons que :

1. $(f_n)$ converge simplement vers $f$ $\mu$-presque partout.
2. Il existe $\varphi$ intégrable sur $E$ telle que pour tout $n \in \mathbb{N}$ et $\mu$-presque tout $x \in E$, $|f_n(x)| \le \varphi(x)$.

Alors :
1. $f$ et les $f_n$ sont intégrables sur $E$
2. $\int_E |f_n - f| d\mu \xrightarrow[n \to \infty]{} 0$
3. $\int_E f_n d\mu \xrightarrow[n \to \infty]{} \int_E f d\mu$

---

</details>

## 10. Convergence uniforme d'une série de fonctions

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Fonctions vectorielles
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $X$ un ensemble et $(E, \|\cdot\|)$ un espace vectoriel normé. Soit $\sum f_n$ une série de fonctions de $X$ vers $E$. On dit que la série $\sum f_n$ converge uniformément sur $X$ si la suite de ses sommes partielles $(S_n)_{n \in \mathbb{N}}$ converge uniformément sur $X$ vers une fonction $S : X \to E$.

---

</details>

<br>

# 📚 Révisions pour le 17/11/2026

**12** Théorèmes

## 1. Caractéristique

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Anneaux
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

La **caractéristique** d'un anneau unitaire $A$ est l'unique $n \in \mathbb{N}$ tel que $\ker \varphi = n\mathbb{Z}$, où $\varphi : \mathbb{Z} \to A, k \mapsto k \cdot 1_A$ est le morphisme canonique.

C'est donc le plus petit entier $n > 0$ tel que $n \cdot 1_A = 0_A$ s'il existe, et $0$ sinon.

---

</details>

## 2. Théorème de Fubini-Tonelli pour les suites

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Analyse réelle
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(a_{n,p})_{(n,p) \in \mathbb{N}^2}$ une famille de réels positifs ou nuls.
Alors on a toujours l'égalité suivante dans $[0, +\infty]$ :
$$\sum\limits_{n=0}^{\infty} \sum\limits_{p=0}^{\infty} a_{n,p} = \sum\limits_{p=0}^{\infty} \sum\limits_{n=0}^{\infty} a_{n,p}$$

---

</details>

## 3. Cosinus de la somme

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Analyse complexe
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soient $a, b \in \mathbb{C}$. On a :

Moyen mnémotechnique : "sico cosi coco - sisi"

$$\cos(a+b) = \cos(a)\cos(b) - \sin(a)\sin(b)$$
En particulier, pour $b=a$ :
$$\cos(2a) = \cos^2(a) - \sin^2(a)$$

---

</details>

## 4. Dérivée de la fonction réciproque

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Analyse réelle
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $f : A \to B$ une bijection dérivable sur $A$. Soit $a \in A$.
Si $f'(a) \neq 0$ et si $f^{-1}$ est continue en $b = f(a)$, alors $f^{-1}$ est dérivable en $b$ et :
$$(f^{-1})'(b) = \frac{1}{f'(a)} = \frac{1}{f'(f^{-1}(b))}$$

---

</details>

## 5. Théorème de sommation $\mathcal{L}^1$

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Intégration de Lebesgue
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $\sum f_n$ une série de fonctions mesurables de $(E, \mathcal{A}, \mu)$ dans $\mathbb{C}$.
Supposons que :

1. $\sum\limits_{n=0}^{\infty} \int_E |f_n| d\mu < +\infty$.

Alors 
1. Les $f_n$ sont intégrables sur $E$
2. $\sum f_n$ converge absolument en tout point de $E$ et donc simplement vers une fonction $S \in \mathcal{L}^1(E)$
3. $\int_E \left( \sum_{n=0}^{\infty} f_n(x) \right) d\mu = \sum\limits_{n=0}^{\infty} \int_E f_n(x) d\mu$

---

</details>

## 6. Théorème de Liouville

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Analyse complexe
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Toute fonction holomorphe sur $\mathbb{C}$ bornée est constante.

---

</details>

## 7. Théorème de Bolzano-Weierstrass

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Analyse réelle
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Toute suite bornée de réels (ou d'éléments de $\mathbb{R}^n$) admet au moins une valeur d'adhérence. Autrement dit, on peut en extraire une sous-suite convergente.

---

</details>

## 8. Inégalité des pentes

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Analyse réelle
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $I$ un intervalle de $\mathbb{R}$ et $f : I \to \mathbb{R}$ une fonction convexe. Soient $a, b, c \in I$ tels que $a < b < c$.
Alors :
$$\frac{f(b)-f(a)}{b-a} \le \frac{f(c)-f(a)}{c-a} \le \frac{f(c)-f(b)}{c-b}$$
Autrement dit, la fonction taux d'accroissement $T_f : (x, y) \mapsto \frac{f(y)-f(x)}{y-x}$ définie sur $\{(x, y) \in I^2, x \neq y\}$ est croissante par rapport à chacune de ses variables.

---

</details>

## 9. Morphismes d'anneaux, isomorphismes, endomorphismes, automorphismes

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Anneaux
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Une application $\varphi : A \to B$ est un **morphisme d'anneaux** si :

- $\forall x, y \in A, \varphi(x+y) = \varphi(x) + \varphi(y)$
- $\forall x, y \in A, \varphi(xy) = \varphi(x)\varphi(y)$
- $\varphi(1_A) = 1_B$

$\ker \varphi = \{x \in A, \varphi(x) = 0_B\}$ est un **idéal** de $A$. Réciproquement, si $I$ est un idéal de $A$, alors I est le noyau d'un morphisme d'anneaux canonique $\pi : A \to A/I$.

On parle d'**isomorphisme**, **endomorphisme** ou **automorphisme** selon les propriétés usuelles.

---

</details>

## 10. Théorème des valeurs intermédiaires

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Analyse réelle
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soient $a, b \in \mathbb{R}$ tels que $a < b$. Soit $f : [a, b] \to \mathbb{R}$ une fonction continue sur le segment $[a, b]$.
Pour tout réel $y$ compris entre $f(a)$ et $f(b)$, il existe au moins un réel $c \in [a, b]$ tel que :
$$f(c) = y$$
Autrement dit, l'image d'un intervalle par une fonction continue est un intervalle.

---

</details>

## 11. Théorème de factorisation dans un anneau

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Anneaux
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $f : A \to B$ un morphisme d'anneaux et $I$ un idéal de $A$.

$I \subseteq \ker f$ $\iff$ $\exists!$ morphisme d'anneaux $\bar{f} : A/I \to B$ tel que $f = \bar{f} \circ \pi$, où $\pi : A \to A/I$ est la projection canonique, c'est-à-dire tel que le diagramme suivant commute :
<p align="center">
  <img src="data/img/dessins théorèmes/anneaux_1.png" width="300">
</p>

En particulier, si $I = \ker f$, alors $\bar{f}$ induit un **isomorphisme** :
$$A/\ker f \simeq \text{Im } f$$

---

</details>

## 12. Théorème de Fubini-Lebesgue pour les suites

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Analyse réelle
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(a_{n,p})_{(n,p) \in \mathbb{N}^2}$ une famille de nombres complexes.
On suppose que la famille est sommable, c'est-à-dire que l'une des sommes itérées des modules converge :
$$\sum\limits_{n=0}^{\infty} \sum\limits_{p=0}^{\infty} |a_{n,p}| < +\infty$$
Alors les sommes itérées convergent absolument et on a l'égalité :
$$\sum\limits_{n=0}^{\infty} \sum\limits_{p=0}^{\infty} a_{n,p} = \sum\limits_{p=0}^{\infty} \sum\limits_{n=0}^{\infty} a_{n,p}$$

---

</details>

<br>

# 📚 Révisions pour le 20/11/2026

**8** Théorèmes

## 1. Intégrale de Lebesgue d'une fonction mesurable quelconque

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Intégration de Lebesgue
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $f : (E, \mathcal{A}) \to ({\mathbb{R}}, \mathcal{B}({\mathbb{R}}))$ mesurable. On dit que f est intégrable si $\int_E |f| d\lambda < +\infty$. On définit dans ce cas l'intégrale de Lebesgue de $f$ sur $E$ par :
$$
\int_E f d\lambda = \int_E f^+ d\lambda - \int_E f^- d\lambda
$$

Si $f$ est à valeurs dans $\mathbb{C}$, on dit que $f$ est intégrable si $\int_E |f| d\lambda < +\infty$. On définit dans ce cas l'intégrale de Lebesgue de $f$ sur $E$ par :
$$
\int_E f d\lambda = \int_E \Re(f) d\lambda + i \int_E \Im(f) d\lambda
$$

---

</details>

## 2. Intégrale de Lebesgue d'une fonction étagée, et d'une fonction mesurable positive

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Intégration de Lebesgue
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $f : (E, \mathcal{A}) \to (\mathbb{R}, {\mathcal{B(\mathbb{R})}})$ une fonction étagée. On définit l'intégrale de Lebesgue de $f$ sur $E$ par :
$$
\int_E f d\lambda = \sum_{\alpha \in f(E)} \alpha \lambda(f^{-1}(\{\alpha\}))
$$

Soit $f : (E, \mathcal{A}) \to ([0, +\infty], \mathcal{B}([0, +\infty]))$ une fonction mesurable positive. On définit l'intégrale de Lebesgue de $f$ sur $E$ par :

$$
\int_E f d\lambda = \sup \left\{ \int_E s d\lambda : s \text{ est étagée et } 0 \leq s \le f \right\}
$$

---

</details>

## 3. Fonctions étagées et théorème fondamental de l'approximation

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Intégration de Lebesgue
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

$s : (E, \mathcal{A}) \to (\mathbb{R}, {\mathcal{B(\mathbb{R})}})$ est dite étagée si elle est mesurable et prend un nombre fini de valeurs.

Pour tout $f : (E, \mathcal{A}) \to (\mathbb{R}, {\mathcal{B(\mathbb{R})}})$ mesurable positive, il existe une suite croissante de fonctions étagées positives $(s_n)$ telle que $s_n \to f$ simplement.

---

</details>

## 4. Mesure de Lebesgue $\lambda$ sur $\mathbb{R}^d$

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Intégration de Lebesgue
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Il existe une unique mesure $\lambda$ sur $(\mathbb{R}^d, \mathcal{B}(\mathbb{R}^d))$ telle que $\lambda(]a_1, b_1[ \times \cdots \times ]a_d, b_d[) = \prod_{i=1}^d (b_i - a_i)$ pour tout $a_i < b_i$.

De plus, $\lambda$ est $\sigma$-finie et invariante par translation.

---

</details>

## 5. Théorème de convergence monotone / Beppo-Levi

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Intégration de Lebesgue
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(f_n)$ une suite croissante de fonctions à valeurs dans $[0, +\infty]$ mesurables sur $(E, \mathcal{A})$, alors $f = \lim_{n \to +\infty} f_n$ est mesurable positive et :
$$
\int_E f d\lambda = \lim_{n \to +\infty} \int_E f_n d\lambda
$$

---

</details>

## 6. Propriétés de l'intégrale de Lebesgue

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Intégration de Lebesgue
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $f : (E, \mathcal{A}) \to [0, +\infty]$ mesurable.

1. Si $A \in \mathcal{A}$, $\mu (A) = 0 \implies \int_A f d\lambda = 0$.
2. $\int_E f d\lambda = \int_E f\mathbb{1}_{f>0} d\lambda$
3. $\int_E f d\lambda = 0 \iff f = 0$ presque partout.
4. Si $\int_E f d\lambda < +\infty$, alors $f < +\infty$ presque partout.

De plus, si $f$ est mesurable à valeurs dans $\mathbb{C}$ :
$$
\left| \int_E f d\lambda \right| \leq \int_E |f| d\lambda
$$

---

</details>

## 7. Mesurabilité terme à terme

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Intégration de Lebesgue
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $f1, f2, \ldots, fn$ des fonctions de $(E, \mathcal{A})$ dans $(E_i, \mathcal{A}_i)$, $i = 1, \ldots, n$. Posons $f = (f1, f2, \ldots, fn)$ : E $\to E_1 \times E_2 \times \ldots \times E_n$. 

Alors $f$ est $(A, \mathcal{A}_1 \otimes \ldots \otimes \mathcal{A}_n)$-mesurable si et seulement si $f_i$ est $(A, \mathcal{A}_i)$-mesurable pour tout $i = 1, \ldots, n$

---

</details>

## 8. Inégalité de Markov

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Intégration de Lebesgue
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $f : (E, \mathcal{A}) \to ([0, +\infty], \mathcal{B}([0, +\infty]))$ une fonction mesurable. Alors pour tout $\alpha > 0$ :

$$
\lambda(\{x \in E : f(x) \geq \alpha\}) \leq \frac{1}{\alpha} \int_E f d\lambda
$$

---

</details>

<br>

# 📚 Révisions pour le 21/11/2026

**13** Théorèmes

## 1. Théorème de prolongement d'une fonction uniformément continue

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Topologie
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(E,d)$ et $(F, \delta)$ deux espaces métriques et $A \subseteq E$. On suppose que $F$ est complet. Soit $f : A \to F$ une fonction uniformément continue.

Alors il existe une unique fonction continue $\tilde{f} : \overline{A} \to F$ telle que $\tilde{f}_{|A} = f$. De plus, $\tilde{f}$ est uniformément continue.

---

</details>

## 2. Caractérisation des matrices diagonalisables

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Algèbre linéaire
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Une matrice $A \in \mathcal{M}_n(\mathbb{K})$ est diagonalisable sur $\mathbb{K}$ si et seulement si l'une des conditions suivantes est vérifiée :

1. $\chi_A$ est scindé (ie. u est scindé) sur $\mathbb{K}$ et la dimension de chaque sous-espace propre est égale à la multiplicité de la valeur propre correspondante.
2. Son polynôme minimal $\pi_A$ est scindé à racines simples sur $\mathbb{K}$.

---

</details>

## 3. Décomposition de Dunford

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Algèbre linéaire
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $E$ un espace vectoriel de dimension finie sur $\mathbb{K}$. Soit $u \in \mathcal{L}(E)$ un endomorphisme dont le polynôme caractéristique est scindé sur $\mathbb{K}$.
Alors il existe un unique couple $(d, n) \in \mathcal{L}(E)^2$ tel que :

1. $u = d + n$
2. $d$ est diagonalisable et $n$ est nilpotent
3. $d$ et $n$ commutent ($d \circ n = n \circ d$)

De plus, $d$ et $n$ sont des polynômes en $u$.

---

</details>

## 4. Théorème des zéros isolés

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Analyse complexe
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $U$ un ouvert connexe de $\mathbb{C}$ et soit $f : U \to \mathbb{C}$ une fonction holomorphe. Si l'ensemble
$$
f^{-1}(\{0\}) = \{z \in U \mid f(z) = 0\}
$$
admet un point d'accumulation dans $U$, alors $f$ est identiquement nulle sur $U$.

---

</details>

## 5. Théorème de Cayley-Hamilton

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Algèbre linéaire
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $E$ un espace vectoriel de dimension finie $n$. Pour tout endomorphisme $u \in \mathcal{L}(E)$, son polynôme caractéristique $\chi_u$ est un polynôme annulateur de $u$ :
$$\chi_u(u) = 0_{\mathcal{L}(E)}$$

---

</details>

## 6. Caractérisation des matrices trigonalisables

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Algèbre linéaire
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $A \in \mathcal{M}_n(\mathbb{K})$. Les propositions suivantes sont équivalentes :

1. $A$ est trigonalisable sur $\mathbb{K}$.
2. $\chi_A$ est scindé sur $\mathbb{K}$.
3. $\pi_A$ est scindé sur $\mathbb{K}$.

---

</details>

## 7. Propriété de Borel-Lebesgue

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Topologie
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(E,d)$ un espace métrique, $A \subseteq E$. Alors $A$ est compact si et seulement si toute famille d'ouverts de $E$ qui recouvre $A$ admet un sous-recouvrement fini.

Ceci équivaut à : de toute famille de fermés de $E$ dont l'intersection est vide dans $A$, on peut extraire une sous-famille finie dont l'intersection est vide dans $A$.

---

</details>

## 8. Théorème spectral

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Algèbre linéaire
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $E$ un espace euclidien (espace vectoriel réel muni d'un produit scalaire). Soit $u \in \mathcal{L}(E)$ un endomorphisme symétrique.

Alors il existe une base orthonormée de $E$ composée de vecteurs propres de $u$. En particulier, $u$ est diagonalisable.

Version matricielle :
Soit $A \in \mathcal{M}_n(\mathbb{R})$ une matrice symétrique. Alors il existe $P \in \mathcal{O}_n(\mathbb{R}), D \in \mathcal{D}_n(\mathbb{R})$ telles que :
$$ A = P^T D P$$

---

</details>

## 9. Théorème du prolongement analytique

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Analyse complexe
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $U$ un ouvert connexe de $\mathbb{C}$, $z_0 \in U$ et $f : U \to \mathbb{C}$ une fonction analytique.

$$\left[\forall n \in \mathbb{N},\ f^{(n)}(z_0)=0\right] \Longleftrightarrow f \equiv 0.$$

---

</details>

## 10. Endomorphismes cycliques

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Algèbre linéaire
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Un endomorphisme $u \in \mathcal{L}(E)$ est dit **cyclique** ssi $\exists x \in E$ tel que $(x, u(x), u^2(x), \dots, u^{n-1}(x))$ forme une base de $E$.

Ceci équivaut à $\pi_u = \chi_u$

Si $u \in \mathcal{L}(E)$ est diagonalisable, on a même les équivalences suivantes :
1. $u$ est cyclique
2. $C(u) = \mathbb{K}[u]$
3. $\chi_u$ est à racines simples

---

</details>

## 11. Commutant d'un endomorphisme

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Algèbre linéaire
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $u \in \mathcal{L}(E)$. Le commutant de $u$ est l'ensemble $C(u) = \{v \in \mathcal{L}(E) : u \circ v = v \circ u\}$. C'est une sous-algèbre de $\mathcal{L}(E)$.

Si $u$ est diagonalisable de valeurs propres $\lambda_1, \dots, \lambda_p$ et d'espaces propres associés $E_{\lambda_1}, \dots, E_{\lambda_p}$, alors l'application suivante est un isomorphisme d'algèbres :
$$\varphi : \begin{cases} C(u) \to \mathcal{L}(E_{\lambda_1}) \times \dots \times \mathcal{L}(E_{\lambda_p}) \\ v \mapsto (v_{|E_{\lambda_1}}, \dots, v_{|E_{\lambda_p}}) \end{cases}$$
En particulier, $\dim(C(u)) = \sum\limits_{i=1}^p \dim(E_{\lambda_i})^2$.

Si $u$ est diagonalisable, on a l'équivalence :
$$C(u) = \mathbb{K}[u] \iff u \text{ est à valeurs propres simples}$$
Dans ce cas, $\dim(C(u)) = n$.

Le **bicommutant** de $u$ est $C_2(u) = \{w \in \mathcal{L}(E) : \forall v \in C(u), v \circ w = w \circ v\}$.
On a toujours l'égalité :
$$C_2(u) = \mathbb{K}[u]$$

---

</details>

## 12. Théorème de Heine-Borel

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Topologie
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(E, d)$ un espace métrique. Alors une partie $A \subseteq E$ est compacte si et seulement si elle est séquentiellement compacte.

Propriété de Borel-Lebesgue $\iff$ Propriété de Bolzano-Weierstrass

---

</details>

## 13. Propriété de Bolzano-Weierstrass

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Topologie
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(E, d)$ un espace métrique. Alors une partie $A \subseteq E$ est séquentiellement compacte si et seulement si toute suite d'éléments de $A$ admet une sous-suite convergente vers un élément de $A$.

---

</details>

<br>

# 📚 Révisions pour le 22/11/2026

**7** Théorèmes

## 1. Limite uniforme de fonctions bornées

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Fonctions vectorielles
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $X$ un ensemble et $(E, \|\cdot\|)$ un espace vectoriel normé. Soit $(f_n)_{n \in \mathbb{N}}$ une suite de fonctions bornées de $X$ vers $E$. Si la suite $(f_n)$ converge uniformément vers une fonction $f : X \to E$, alors $f$ est bornée sur $X$.

---

</details>

## 2. Caractérisation racine d'un polynôme, lien nombre de racines / degré, degré d'un produit de polynômes

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Anneaux
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $A$ un anneau commutatif et $P \in A[X]$. Alors $a \in A$ est racine de $P$ si et seulement si $(X - a) \mid P$ dans $A[X]$.

Si $A$ est intègre, alors le nombre de racines distinctes de $P$ dans $A$ est inférieur ou égal au degré de $P$.

$\forall P, Q \in A[X]$, $\deg(PQ) \le \deg(P) + \deg(Q)$.

Si $A$ est intègre, alors $\deg(PQ) = \deg(P) + \deg(Q)$.

---

</details>

## 3. $1^{\text{er}}$ théorème d'isomorphisme pour les anneaux

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Anneaux
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soient $A, B$ deux anneaux et $\varphi : A \to B$ un morphisme d'anneaux.
Alors $\text{Ker}(\varphi)$ est un idéal de $A$, $\text{Im}(\varphi)$ est un sous-anneau de $B$, et $\varphi$ induit un isomorphisme d'anneaux :
$$\bar{\varphi} : A/\text{Ker}(\varphi) \xrightarrow{\sim} \text{Im}(\varphi)$$

---

</details>

## 4. Compacts en dimension finie

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Topologie
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Dans un espace vectoriel normé de dimension finie, les fermés bornés sont compacts.

---

</details>

## 5. Limite uniforme de fonctions continues

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Fonctions vectorielles
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $X$ un espace métrique et $(E, \|\cdot\|)$ un espace vectoriel normé. Soit $(f_n)_{n \in \mathbb{N}}$ une suite de fonctions de $X$ vers $E$. Si chaque fonction $f_n$ est continue sur $X$ et si la suite $(f_n)$ converge uniformément vers une fonction $f : X \to E$, alors $f$ est continue sur $X$.

---

</details>

## 6. Polynôme

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Anneaux
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $A$ un anneau commutatif. L'anneau des polynômes à une indéterminée $X$ à coefficients dans $A$ est l'ensemble :
$$A[X] = \left\{ \sum_{i=0}^n a_i X^i : n \in \mathbb{N}, a_i \in A \right\}$$

---

</details>

## 7. Espace métrique séparable

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Topologie
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Un espace métrique $(E, d)$ est dit **séparable** s'il existe une partie de $E$ dénombrable dense.

---

</details>

<br>

# 📚 Révisions pour le 23/11/2026

**20** Théorèmes

## 1. Variance, lemme de König-Huygens et écart-type

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Probabilités
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $X$ une variable aléatoire réelle qui admet un moment d'ordre 2. On définit la variance de $X$ par :
$$
\text{Var}(X) = \mathbb{E}[(X - \mathbb{E}[X])^2]
$$

Le lemme de König-Huygens permet d'exprimer la variance en fonction du moment d'ordre 2 et de l'espérance :
$$
\text{Var}(X) = \mathbb{E}[X^2] - \mathbb{E}[X]^2
$$

L'écart-type de $X$ est défini par :
$$
\sigma(X) = \sqrt{\text{Var}(X)}
$$

---

</details>

## 2. Théorème de convergence dominée

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Probabilités
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $X$ et $(X_n)_{n \geq 1}$ des variables aléatoires complexes. On suppose :
1. $X_n \to X$ presque sûrement.
2. Il existe une variable aléatoire positive intégrable $Z$ telle que pour tout $n \geq 1$, $|X_n| \leq Z$ presque sûrement.

Alors les $X_n$ et $X$ sont intégrables, et on a :
1. $\mathbb{E}[X_n] \to \mathbb{E}[X]$
2. $\mathbb{E}[|X_n - X|] \to 0$.

---

</details>

## 3. Inégalité de Markov

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Probabilités
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $X$ une variable aléatoire réelle positive, $a > 0$, et $\varphi$ une fonction croissante de $\mathbb{R}_+$ dans $\mathbb{R}_+$ éventuellement nulle en 0 mais nulle part ailleurs. Alors :
$$
\mathbb{P}(X \geq a) \leq \frac{\mathbb{E}[\varphi(X)]}{\varphi(a)}
$$

---

</details>

## 4. Inégalité de Bienaymé-Tchebychev

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Probabilités
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $X$ une variable aléatoire réelle qui admet un moment d'ordre 2, et $a > 0$. Alors :
$$
\mathbb{P}(|X - \mathbb{E}[X]| \geq a) \leq \frac{\text{Var}(X)}{a^2}
$$

---

</details>

## 5. Inégalité de Hölder pour l'espérance

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Probabilités
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $X$ et $Y$ deux variables aléatoires à valeurs dans $[0, +\infty)$, et $p, q > 1$ tels que $\frac{1}{p} + \frac{1}{q} = 1$. Alors :
$$
\mathbb{E}[|XY|] \leq \mathbb{E}[|X|^p]^{1/p} \mathbb{E}[|Y|^q]^{1/q}
$$

Ainsi, si $X$ et $Y$ sont complexes, que $X$ est $p$-intégrable et $Y$ est $q$-intégrable, alors $XY$ est intégrable et on a :
$$
\mathbb{E}[XY] \leq \mathbb{E}[|X|^p]^{1/p} \mathbb{E}[|Y|^q]^{1/q}
$$

---

</details>

## 6. Espérance et variable aléatoire intégrable

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Probabilités
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(\Omega, \mathcal{F}, \mathbb{P})$ un espace de probabilité, et $X : \Omega \to [0, +\infty]$ une variable aléatoire.

$$
\mathbb{E}[X] = \int_\Omega X \, d\mathbb{P} = \int_\Omega X(\omega) \, d\mathbb{P}(\omega)
$$

Si $X : \Omega \to \mathbb{C}$ variable aléatoire, on dit que $X$ est $\mathbb{P}$-intégrable si $\mathbb{E}[|X|] < +\infty$. Dans ce cas, on définit l'espérance de $X$ par :

$$
\mathbb{E}[X] = \int_\Omega X \, d\mathbb{P} = \int_\Omega X(\omega) \, d\mathbb{P}(\omega)
$$

Propriétés de l'espérance :

1. Linéarité : Pour toutes variables aléatoires intégrables $X$ et $Y$, et pour tous scalaires $a, b \in \mathbb{C}$, on a :
   $$
   \mathbb{E}[aX + bY] = a\mathbb{E}[X] + b\mathbb{E}[Y]
   $$

2. Positivité : Si $X \geq Y$ presque sûrement, alors $\mathbb{E}[X] \geq \mathbb{E}[Y]$ où X et Y sont réelles.
3. Inégalité triangulaire : Pour toute variable aléatoire intégrable $X$, on a :
   $$
   |\mathbb{E}[X]| \leq \mathbb{E}[|X|]
   $$
4. Définie : Si $X$ : $\Omega \to [0, +\infty]$, alors $\mathbb{E}[X] = 0$ si et seulement si $X = 0$ presque sûrement.
5. Si $X$ : $\Omega \to [0, +\infty]$, $\mathbb{E}[X] < +\infty$ alors $X < +\infty$ presque sûrement.
6. Si $X$ : $\Omega \to \mathbb{C}$ $\mathbb{P}$-intégrable, $\mathbb{E}[|X|] = |\mathbb{E}[X]|$ alors $X = e^{i\theta} |X|$ presque sûrement pour un certain $\theta \in \mathbb{R}$.
7. Si $X$ : $\Omega \to [0, +\infty]$ bornée par $M > 0$ presque sûrement, alors $\mathbb{E}[X] \leq M$.

---

</details>

## 7. Adhérence des matrices diagonalisables

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Algèbre linéaire
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

$$
\overline{D_n(\mathbb{C})} = M_n(\mathbb{C})
$$

$$
\overline{D_n(\mathbb{R})} = T_n(\mathbb{R})
$$

---

</details>

## 8. Théorème d'interversion somme et espérance

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Probabilités
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(X_n)_{n \geq 1}$ une suite de variables aléatoires réelles positives, et soit $X = \sum_{n=1}^{+\infty} X_n$.
Alors $X$ est une variable aléatoire réelle positive, et on a :
$$
\mathbb{E}[X] = \sum_{n=1}^{+\infty} \mathbb{E}[X_n]
$$

<details>
<summary>Idée de preuve</summary>

---

Vérifier que $X$ est bien une variable aléatoire, puis appliquer le théorème de convergence monotone à la suite $(S_n)_{n \geq 1}$ définie par $S_n = \sum_{k=1}^{n} X_k$.

</details>

---

</details>

## 9. Théorème de représentation de Doob

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Probabilités
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(\Omega, \mathcal{F}, \mathbb{P})$ un espace de probabilité, $(E, \mathcal{E})$ un espace mesurable, et $X : \Omega \to E$ une variable aléatoire. Soit $Y : \Omega \to \mathbb{R}$ $\sigma(X)$-mesurable.

Alors il existe une fonction mesurable $\varphi : E \to \mathbb{R}$ telle que :
$$
Y = \varphi(X)
$$

Cas général : Soit $(X_i)_{1 \leq i \leq n}$ une famille de variables aléatoires définies sur $(\Omega, \mathcal{F}, \mathbb{P})$ et à valeurs dans des espaces mesurables $(E_i, \mathcal{E}_i)$. Soit $Y : \Omega \to \mathbb{R}$ $\sigma(X_i, 1 \leq i \leq n)$-mesurable.

Alors il existe une fonction mesurable $\varphi : E_1 \times \cdots \times E_n \to \mathbb{R}$ telle que :
$$
Y = \varphi(X_1, \ldots, X_n)
$$

---

</details>

## 10. Lemme de Fatou

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Probabilités
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(X_n)_{n \geq 1}$ une suite de variables aléatoires réelles à valeurs dans $[0, +\infty]$, et soit $X = \liminf_{n \to +\infty} X_n$.

Alors $X$ est une variable aléatoire réelle positive, et on a :
$$
\mathbb{E}[X] \leq \liminf_{n \to +\infty} \mathbb{E}[X_n]
$$
C'est-à-dire :
$$
\mathbb{E}[\liminf_{n \to +\infty} X_n] \leq \liminf_{n \to +\infty} \mathbb{E}[X_n]
$$

---

</details>

## 11. Théorème d'interversion somme et espérance $l^1$

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Probabilités
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(X_n)_{n \geq 1}$ une suite de variables aléatoires complexes telles que $\sum_{n=1}^{+\infty} \mathbb{E}[|X_n|] < +\infty$.

Alors :
1. presque sûrement, la série $\sum_{n=1}^{+\infty} |X_n|$ converge
2. Il existe une variable aléatoire complexe $Y$ telle que $Y = \sum_{n=1}^{+\infty} X_n$ presque sûrement
3. $\mathbb{E}[Y] = \sum_{n=1}^{+\infty} \mathbb{E}[X_n]$
4. $\mathbb{E}[|Y - \sum_{k=1}^{n} X_k|] \to 0$ lorsque $n \to +\infty$.

On écrira malgré un léger abus de notation : 
$$
\mathbb{E}\left[\sum_{n=1}^{+\infty} X_n\right] = \sum_{n=1}^{+\infty} \mathbb{E}[X_n]
$$

---

</details>

## 12. Moment absolu d'ordre $p$ d'une variable aléatoire

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Probabilités
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $X$ une variable aléatoire complexe, et $p > 0$. On définit le moment absolu d'ordre $p$ de $X$ par :
$$
\mathbb{E}[|X|^p] = \int_\Omega |X(\omega)|^p \, d\mathbb{P}(\omega)
$$

Si $\mathbb{E}[|X|^p] < +\infty$, on dit que $X$ est $p$-intégrable. et on définit son moment d'ordre $p$ par :
$$
\mathbb{E}[X^p] = \int_\Omega X(\omega)^p \, d\mathbb{P}(\omega)
$$

Pour $0<p<q$, si $X$ est $q$-intégrable, alors $X$ est $p$-intégrable et on a :
$$
\mathbb{E}[|X|^p]^{1/p} \leq \mathbb{E}[|X|^q]^{1/q}
$$

---

</details>

## 13. Tribu engendrée par une famille de variables aléatoires

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Probabilités
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(X_i)_{i \in I}$ une famille de variables aléatoires définies sur $(\Omega, \mathcal{F}, \mathbb{P})$ et à valeurs dans des espaces mesurables $(E_i, \mathcal{E}_i)$. 

La tribu engendrée par cette famille est la plus petite tribu $\sigma(X_i, i \in I)$ sur $\Omega$ telle que chaque $X_i$ soit mesurable. Elle est donnée par :
$$
\sigma(X_i, i \in I) = \sigma(\{X_i^{-1}(A) : A \in \mathcal{E}_i, i \in I\})
$$

---

</details>

## 14. Groupe parfait

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Groupes
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Un groupe $G$ est dit parfait si $D(G) := [G,G] = G$.

---

</details>

## 15. Caractérisation des endomorphismes nilpotents

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Algèbre linéaire
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $u \in \mathcal{L}(E)$. Les propositions suivantes sont équivalentes :
1. $u$ est nilpotent
2. $\pi_u(X) = X^m$, $m \in \mathbb{N}^*$
3. $\chi_u(X) = X^n$
4. $u$ est trigonalisable et $\mathrm{Sp}(u) = \{0\}$
5. La matrice de $u$ dans une base convenable est triangulaire supérieure stricte.

---

</details>

## 16. Inégalité de Jensen pour l'espérance

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Probabilités
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $X$ une variable aléatoire réelle intégrable, et $\varphi : \mathbb{R} \to \mathbb{R}$ une fonction convexe.

Si $\mathbb{E}[|\varphi(X)|] < +\infty$, alors :
$$    
\varphi(\mathbb{E}[X]) \leq \mathbb{E}[\varphi(X)]
$$

---

</details>

## 17. Théorème de convergence monotone pour l'espérance

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Probabilités
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(X_n)_{n \geq 1}$ une suite de variables aléatoires réelles positives croissantes presque sûrement, et soit $X = \lim_{n \to +\infty} X_n$.

Alors $X$ est une variable aléatoire réelle positive, et on a :
$$
\mathbb{E}[X] = \lim_{n \to +\infty} \mathbb{E}[X_n]
$$

---

</details>

## 18. Décomposition de Frobenius

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Algèbre linéaire
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $u \in \mathcal{L}(E)$. Il existe $B$ une base de $E$, et des polynômes $P_1 | P_2 | \ldots | P_r$ unitaires de degré $\geq 1$ tels que la matrice de $u$ dans la base $B$ soit de la forme :

$$
\begin{pmatrix}
C(P_1) & 0 & \ldots & 0 \\
0 & C(P_2) & \ldots & 0 \\
\vdots & \vdots & \ddots & \vdots \\
0 & 0 & \ldots & C(P_r)
\end{pmatrix}
$$

De plus, les polynômes $P_1, \ldots, P_r$ sont uniques.

---

</details>

## 19. Liminf et Limsup d'une suite d'événements

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Probabilités
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(A_n)_{n \geq 1}$ une suite d'événements.

$$
\liminf_{n \to +\infty} A_n = \bigcup_{n=1}^{\infty} \bigcap_{k=n}^{\infty} A_k
$$
$$
\limsup_{n \to +\infty} A_n = \bigcap_{n=1}^{\infty} \bigcup_{k=n}^{\infty} A_k
$$

On peut retrouver ces formules à l'aide des fonctions indicatrices. En effet, on a :
$$
\mathbf{1}_{\liminf_{n \to +\infty} A_n} = \liminf_{n \to +\infty} \mathbf{1}_{A_n}
$$
$$
\mathbf{1}_{\limsup_{n \to +\infty} A_n} = \limsup_{n \to +\infty} \mathbf{1}_{A_n}
$$

$\limsup_{n \to +\infty} A_n$ correspond à l'événement "Une infinité de $A_n$ sont réalisés"

$\liminf_{n \to +\infty} A_n$ correspond à l'événement "Tous les $A_n$ sont réalisés à partir d'un certain rang".

---

</details>

## 20. Variable aléatoire

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Probabilités
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(\Omega, \mathcal{F}, \mathbb{P})$ un espace de probabilité, et $(E, \mathcal{E})$ un espace mesurable. Une variable aléatoire est une fonction mesurable $X : \Omega \to E$.

---

</details>

<br>

# 📚 Révisions pour le 24/11/2026

**3** Théorèmes

## 1. Résidus

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Analyse complexe
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $U$ un ouvert de $\mathbb{C}$, $z_0 \in U$, et $f : U \setminus \{z_0\} \to \mathbb{C}$ holomorphe. On note
$$f(z) = \sum\limits_{n=-\infty}^{+\infty} a_n(z - z_0)^n$$
le développement en série de Laurent de $f$ en $z_0$. On définit le **résidu** de $f$ en $z_0$ par :
$$\text{Res}(f, z_0) = a_{-1}$$

---

</details>

## 2. Développement limité du cosinus

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Analyse réelle
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Pour tout $x \in \mathbb{R}$ :
$$ \cos(x) = \sum\limits_{k=0}^{\infty} (-1)^k \frac{x^{2k}}{(2k)!}$$

---

</details>

## 3. Théorème chinois dans un anneau principal

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Anneaux
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $A$ un anneau principal, et $a, b \in A$ deux éléments premiers entre eux (i.e. tels que $\text{pgcd}(a, b) = 1$).
Alors le morphisme naturel
$$ \varphi : A/(ab) \to A/(a) \times A/(b) $$
est un isomorphisme d'anneaux, dont on peut expliciter la réciproque à l'aide d'une relation de Bézout entre $a$ et $b$ : si $au + bv = 1$, l'antécédent de $(\bar{x}, \bar{y}) \in A/(a) \times A/(b)$ par ce morphisme est la classe de $auy + bvx$ dans $A/(ab)$.

Par récurrence, on peut étendre ce résultat à $a_1, \dots, a_n$ deux-à-deux premiers entre eux.

---

</details>

<br>

# 📚 Révisions pour le 25/11/2026

**13** Théorèmes

## 1. Corps

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Corps
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $A$ un anneau commutatif intègre unitaire. A est un corps si et seulement si $A^\times = A \setminus \{0\}$.

En particulier, il est intègre donc différent de $\{0\}$, ce qui impose $1 \neq 0$.

---

</details>

## 2. Caractérisation de la liberté d'une famille avec les mineurs

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Algèbre linéaire
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Une famille de vecteurs $(v_1, \ldots, v_m)$ dans un espace vectoriel $E$ de dimension $n$ est libre si et seulement si la matrice formée par les vecteurs $v_1, \ldots, v_m$ (considérés comme colonnes, dans une base de $E$) possède un mineur d'ordre $m$ non nul. En particulier, si $m > n$, la famille est forcément liée.

Exemple : produit vectoriel de deux vecteurs dans $\mathbb{R}^3$ :

Soit $u = (u_1, u_2, u_3)$ et $v = (v_1, v_2, v_3)$ deux vecteurs de $\mathbb{R}^3$. Le produit vectoriel $u \wedge v$ est défini par :
$$
u \wedge v = \left( 
\begin{vmatrix} u_2 & v_2 \\ u_3 & v_3 \end{vmatrix}, 
-\begin{vmatrix} u_1 & v_1 \\ u_3 & v_3 \end{vmatrix}, 
\begin{vmatrix} u_1 & v_1 \\ u_2 & v_2 \end{vmatrix} 
\right).
$$

$(u,v)$ forme une famille libre si et seulement si $u \wedge v \neq 0$, c'est-à-dire si et seulement si une coordonnée de $u \wedge v$ est non nulle, qui sont les mineurs d'ordre 2 de la matrice formée par $u$ et $v$.

---

</details>

## 3. Inégalité de Hölder

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Intégration de Lebesgue
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(E, \mathcal{A}, \mu)$ un espace mesuré et $p, q \in [1, +\infty]$ tels que $\frac{1}{p} + \frac{1}{q} = 1$. Alors pour toutes fonctions mesurables $f, g : E \to \mathbb{C}$, on a l'inégalité suivante :

$$
\int_E |f g| \, d\mu \leq \left( \int_E |f|^p \, d\mu \right)^{1/p} \left( \int_E |g|^q \, d\mu \right)^{1/q}.
$$

<details>
<summary>Idée de preuve</summary>

---

Commencer par le cas où f et g sont normalisées, et prouver par convexité que pour tous $a, b \in \mathbb{R}_+$ :
$$
a b \leq \frac{a^p}{p} + \frac{b^q}{q}.
$$

</details>

---

</details>

## 4. Corps parfait

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Corps
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Un corps $K$ de caractéristique $p > 0$ est parfait si et seulement si le morphisme de Frobenius $\text{Frob} : K \to K$ est surjectif.

En particulier, un corps fini est parfait.

---

</details>

## 5. Morphisme de Frobenius

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Corps
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $K$ un corps de caractéristique $p > 0$. Le morphisme de Frobenius est le morphisme d'anneaux $\text{Frob} : K \to K$ défini par $\text{Frob}(x) = x^p$.

Ce morphisme est injectif, car si $x^p = 0$, alors $x = 0$. S'il est surjectif, on dit que $K$ est parfait.

---

</details>

## 6. Extension de corps

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Corps
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $K, L$ deux corps. On dit que $L$ est une extension du corps $K$, ou $L/K$ est une extension de corps ssi :
$$
\exist \varphi : K \to L \text{ morphisme de corps injectif.}
$$ 

Dans ce cas, $L$ est un $K$-espace vectoriel, et on note $[L : K] = \dim_K L$ le degré de l'extension.

Si $[L : K] < +\infty$, on parle d'extension finie et si $[L : K] = +\infty$, on parle d'extension infinie.

---

</details>

## 7. Sous-corps

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Corps
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $K$ un corps. Un sous-corps de $K$ est un sous-anneau $L \subset K$ qui est lui-même un corps.

Autrement dit $L \in \mathcal{P}(K)$ est un sous-corps de $K$ si :
1. $1 \in L$
2. $\forall x, y \in L, x - y \in L$
3. $\forall x, y \in L^{\times}, x y^{-1} \in L$

---

</details>

## 8. Caractéristique d'un corps

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Corps
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $K$ un corps. La caractéristique de $K$ est le plus petit entier $n \in \mathbb{N}$ tel que $n \cdot 1 = 0$ dans $K$, si un tel entier existe, et $0$ sinon.

Autrement dit, en considérant l'unique morphisme d'anneaux $\varphi : \mathbb{Z} \to K$ tel que $\varphi(1) = 1$, son noyau est un idéal de $\mathbb{Z}$, donc de la forme $n \mathbb{Z}$ pour un certain $n \in \mathbb{N}$. La caractéristique de $K$ est alors définie comme étant cet entier $n$.

Si $n \geq 1$, alors $n \geq 2$ car $\varphi(1) = 1_{K} \neq 0_{K}$, et $Z/n\mathbb{Z}$ est un sous-corps de $K$, donc $n$ est premier. On a donc $\text{car}(K) = 0$ ou $\text{car}(K) = p$ pour un certain nombre premier $p$.

---

</details>

## 9. Théorème de la double limite

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Fonctions vectorielles
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(E,d)$ un espace métrique et $(F,\delta)$ un espace métrique complet. Soit $a \in \overline{E}$ (avec $a \in \overline{\mathbb{R}}$ si $E = \mathbb{R}$). Soit $(f_n)_{n \in \mathbb{N}}$ une suite de fonctions de $E$ vers $F$.
Supposons que :

1. Pour tout $n \in \mathbb{N}$, $\lim_{x \to a} f_n(x) = \lambda_n$ existe dans $F$.
2. La suite $(f_n)$ converge uniformément vers une fonction $f : E \to F$.

Alors :

- La suite $(\lambda_n)_{n \in \mathbb{N}}$ converge vers une limite $\lambda \in F$.
- La fonction $f$ admet une limite en $a$ qui est égale à $\lambda$.

On a alors l'égalité : $\lim_{n \to \infty} \lim_{x \to a} f_n(x) = \lim_{x \to a} \lim_{n \to \infty} f_n(x)$.

---

</details>

## 10. Théorèmes de la base téléscopique

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Corps
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $K \subset L \subset M$ trois corps. Alors :

Si $B$ est une base de $L$ sur $K$ et $C$ une base de $M$ sur $L$, alors $B C = \{b c : b \in B, c \in C\}$ est une base de $M$ sur $K$. (en identifiant les élements des corps à isomorphisme près).

Dans $\mathbb{N} \cup \{+\infty\}$, on a :
$$
[M : K] = [M : L] [L : K].
$$

---

</details>

## 11. Caractérisation des composantes connexes

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Topologie
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $X$ un espace topologique. Soit $(U_i)_{i \in I}$ une une partition de $X$. 

Si les $U_i$ sont ouverts, alors les composantes connexes de $X$ sont exactement les $U_i$.

Si les $U_i$ sont fermés et que $I$ est fini, alors les composantes connexes de $X$ sont exactement les $U_i$.

---

</details>

## 12. Morphisme de corps

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Corps
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $K$ et $L$ deux corps. Un morphisme de corps est un morphisme d'anneaux $f : K \to L$.

Un tel morphisme est injectif, car si $f(x) = 0$ pour un certain $x \in K$, alors $f(x)$ n'est pas inversible dans $L$, donc $x$ n'est pas inversible dans $K$, ce qui implique que $x = 0$.

---

</details>

## 13. Inégalité de Minkowski

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Intégration de Lebesgue
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(E, \mathcal{A}, \mu)$ un espace mesuré et $p \in [1, +\infty]$. Alors pour toutes fonctions $f, g \in L^p(E, \mu)$ (à valeurs dans $\mathbb{R}$ ou $\mathbb{C}$), on a l'inégalité suivante :
$$
\left( \int_E |f + g|^p \, d\mu \right)^{1/p} \leq \left( \int_E |f|^p \, d\mu \right)^{1/p} + \left( \int_E |g|^p \, d\mu \right)^{1/p}.
$$
qu'on peut réécrire :
$$
\|f + g\|_p \leq \|f\|_p + \|g\|_p.
$$

<details>
<summary>Idée de preuve</summary>

---

Utiliser l'inégalité $|f + g|^p \leq (|f| + |g|)(|f + g|)^{p-1}$ pour $p \geq 1$ et l'inégalité de Hölder aux deux termes de la somme de droite développée.

</details>

---

</details>

<br>

# 📚 Révisions pour le 27/11/2026

**12** Théorèmes

## 1. Corps algébriquement clos

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Corps
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Un corps $K$ est dit **algébriquement clos** si tout polynôme non constant $P \in K[X]$ admet une racine dans $K$.

---

</details>

## 2. Corps de rupture

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Corps
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $K$ un corps et $P \in K[X]$ un polynôme unitaire irréductible de degré $n \geq 1$.

Alors $K[X]/(P)$ est un corps de rupture de $P$ sur $K$, et on a $[K[X]/(P) : K] = n$.

En effet, si $x$ est l'image de $X$ dans $K[X]/(P)$, alors $P(x) = 0$ et $\{1, x, \dots, x^{n-1}\}$ est une base de $K[X]/(P)$ sur $K$.

---

</details>

## 3. Règle de Cauchy

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Analyse complexe
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $\sum a_n z^n$ une série entière avec $a_n \neq 0$ pour $n$ assez grand.
Si $\lim_{n \to \infty} |a_n|^{1/n} = \ell \in [0, +\infty]$, alors le rayon de convergence $R$ de la série est :
$$R = \frac{1}{\ell}$$
(avec la convention $1/0 = +\infty$ et $1/\infty = 0$).

---

</details>

## 4. Extension de corps de type fini

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Corps
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $L/K$ une extension de corps. On dit que $L/K$ est de **type fini** s'il existe un nombre fini d'éléments $\alpha_1, \dots, \alpha_n \in L$ tels que $L = K(\alpha_1, \dots, \alpha_n)$.

---

</details>

## 5. Élément et extension algébrique ou transcendante

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Corps
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $K$ un corps et $L$ une extension de $K$. Un élément $x \in L$ est dit **algébrique** sur $K$ s'il existe un polynôme non nul $P \in K[X]$ tel que $P(x) = 0$. Sinon, on dit que $x$ est **transcendant** sur $K$.

L'extension $L/K$ est dite **algébrique** si tout élément de $L$ est algébrique sur $K$. Sinon, on dit que l'extension est **transcendante**.

Si $x \in L$ est algébrique sur $K$, alors il existe un polynôme unitaire irréductible $P \in K[X]$ tel que $P(x) = 0$. On dit que $P$ est le **polynôme minimal** de $x$ sur $K$. Il est unique et son degré est égal à $[K(x) : K]$. L'ensemble des polynômes de $K[X]$ annulant $x$ est l'idéal $(P)$.

---

</details>

## 6. Clôture algébrique

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Corps
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Une extension de corps $L/K$ est une **clôture algébrique** de $K$ si $L$ est algébriquement clos et si $L/K$ est algébrique.

---

</details>

## 7. Corps de décomposition

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Corps
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Le corps de décomposition d'un polynôme $P \in K[X]$ est la plus petite extension de corps $L/K$ telle que $P$ est scindé sur $L$.

Plus précisément, $L = K(\alpha_1, \ldots, \alpha_n)$ où $\alpha_1, \ldots, \alpha_n$ sont les racines de $P$ dans $L$ (hypothèse de minimalité).

Tout polynôme $P \in K[X]$ admet un corps de décomposition $K_P$, et $[K_P : K] \leq \deg(P)!$

De plus, ce corps est unique à isomorphisme de $K$-algèbre près.

---

</details>

## 8. Téléscopie de l'algébricité

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Corps
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $L/K$ une extension de corps et $M/L$ une extension de corps. Si $M/L$ et $L/K$ sont algébriques, alors $M/K$ est algébrique.

---

</details>

## 9. Procédé de calcul du polynôme minimal d'un élément algébrique

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Corps
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $K$ un corps et $L$ une extension finie de $K$. Soit $\beta \in L$ un élément algébrique sur $K$. Notons $\mathcal{P}_{L/K,\beta}$ le polynôme minimal de $\beta$ sur $K$, de degré $r = [K(\beta) : K] \geq 1$.

On considère l'endomorphisme $M_\beta \in \mathcal{L}_K(L)$ suivant :
$$
M_\beta : x \mapsto \beta x
$$

On a alors :
$$
\chi_{L/K,\beta} := \det(X \cdot \text{id}_L - M_\beta) = \mathcal{P}_{L/K,\beta}^{r}
$$

On définit la norme et la trace de $\beta$ sur $K$ par :
$$
\operatorname{N}_{L/K}(\beta) := \det(M_\beta)
\quad \text{et} \quad
\operatorname{Tr}_{L/K}(\beta) := \text{tr}(M_\beta)
$$

Si $\mathcal{P}_{L/K,\beta}$ est de degré $r$ et qu'on connaît ses $r$ racines $\alpha_1, \dots, \alpha_r$, alors :
$$
\operatorname{N}_{L/K}(\beta) = (\prod_{i=1}^r \alpha_i)^{r}
\quad \text{et} \quad
\operatorname{Tr}_{L/K}(\beta) = r \sum_{i=1}^r \alpha_i
$$

---

</details>

## 10. Sous-anneau d'une extension de corps algébrique contenant le corps de base

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Corps
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $L/K$ une extension de corps algébrique et $A$ un sous-anneau de $L$ contenant $K$.

$A$ est un corps.

---

</details>

## 11. Diviseurs de zéro dans un anneau

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Anneaux
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Un élément $x \in A \setminus \{0\}$ est un **diviseur de zéro** s'il existe $y \in A \setminus \{0\}$ tel que $xy = 0$ ou $yx = 0$.

---

</details>

## 12. Caractérisation des extensions algébriques de type fini

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Corps
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $L/K$ une extension de corps. Alors les conditions suivantes sont équivalentes :

1. $L/K$ est algébrique et de type fini.
2. $L/K$ est finie, c'est-à-dire que $[L : K] < \infty$.

---

</details>

<br>

# 📚 Révisions pour le 01/12/2026

**3** Théorèmes

## 1. Théorème de Fubini-Lebesgue

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Intégration de Lebesgue
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(E, \mathcal{A}, \mu)$ et $(F, \mathcal{B}, \nu)$ deux espaces mesurés, avec $\mu$ et $\nu$ des mesures $\sigma$-finies.<br>$(E \times F, \mathcal{A} \otimes \mathcal{B}, \mu \otimes \nu)$ est l'espace produit.<br>Soit $f : E \times F \to \mathbb{C}$ intégrable sur $E \times F$.

Alors :
1. Pour $\mu$-presque tout $y \in F$, la fonction $x \mapsto \int_F f(x, y) \, d\nu(y)$ est bien définie, et intégrable sur $E$.
2. Pour $\nu$-presque tout $x \in E$, la fonction $y \mapsto \int_E f(x, y) \, d\mu(x)$ est bien définie, et intégrable sur $F$.
3. On a l'égalité des intégrales :
$$
\int_{E \times F} f \, d(\mu \otimes \nu) = \int_E \left( \int_F f(x, y) \, d\nu(y) \right) d\mu(x) = \int_F \left( \int_E f(x, y) \, d\mu(x) \right) d\nu(y).
$$

---

</details>

## 2. Lemme de Fatou

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Intégration de Lebesgue
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(E, \mathcal{A}, \mu)$ un espace mesuré et $(f_n)_{n \in \mathbb{N}}$ une suite de fonctions mesurables positives sur $E$. Alors :

$$
\int_E \liminf_{n \to +\infty} f_n \, d\mu \leq \liminf_{n \to +\infty} \int_E f_n \, d\mu.
$$

Pour retenir le sens : ça peut servir à majorer une intégrale, donc la limite est dans l'intégrale à gauche, si $f_n$ converge simplement vers $f$, on a :

$$
\int_E f \, d\mu \leq \liminf_{n \to +\infty} \int_E f_n \, d\mu.
$$

---

</details>

## 3. Théorème de Fubini-Tonelli

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Intégration de Lebesgue
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(E, \mathcal{A}, \mu)$ et $(F, \mathcal{B}, \nu)$ deux espaces mesurés, avec $\mu$ et $\nu$ des mesures $\sigma$-finies.<br>$(E \times F, \mathcal{A} \otimes \mathcal{B}, \mu \otimes \nu)$ est l'espace mesuré produit.<br>Soit $f : E \times F \to [0, +\infty]$ une fonction $\mathcal{A} \otimes \mathcal{B}$-mesurable. 

Alors :
1. La fonction $x \mapsto \int_F f(x, y) \, d\nu(y)$ est $\mathcal{A}$-mesurable sur $E$.
2. La fonction $y \mapsto \int_E f(x, y) \, d\mu(x)$ est $\mathcal{B}$-mesurable sur $F$.
3. On a l'égalité des intégrales :
$$
\int_{E \times F} f \, d(\mu \otimes \nu) = \int_E \left( \int_F f(x, y) \, d\nu(y) \right) d\mu(x) = \int_F \left( \int_E f(x, y) \, d\mu(x) \right) d\nu(y).
$$

---

</details>

<br>

# 📚 Révisions pour le 02/12/2026

**5** Théorèmes

## 1. Limite uniforme de fonctions holomorphes

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Analyse complexe
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $U$ un ouvert de $\mathbb{C}$ et $(f_n)_{n \in \mathbb{N}}$ une suite de fonctions holomorphes sur $U$. On suppose que $(f_n)$ converge uniformément sur tout compact de $U$ vers une fonction $f : U \to \mathbb{C}$.

Alors $f$ est holomorphe sur $U$ et on a $\forall k \in \mathbb{N}$, $(f_n^{(k)})_{n \in \mathbb{N}}$ converge uniformément sur tout compact de $U$ vers $f^{(k)}$.

---

</details>

## 2. Inégalités de Cauchy

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Analyse complexe
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $U$ un ouvert de $\mathbb{C}$, $z_0 \in U$, $r > 0$ tel que $\overline{D(z_0, r)} \subseteq U$. Soit $f : U \to \mathbb{C}$ une fonction holomorphe. Alors
$$\forall n \in \mathbb{N} , |f^{(n)}(z)| \le \frac{n!}{r^n} \sup_{C(z_0, r)} |f|$$

---

</details>

## 3. Chemin opposé

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Analyse complexe
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $U$ un ouvert de $\mathbb{C}$ et $\gamma : [a,b] \to U$ un chemin. On définit le chemin opposé $\tilde{\gamma} : [-b,-a] \to U$ par :
$$ \tilde{\gamma}(t) = \gamma(-t) $$
Alors $\int_{\tilde{\gamma}} f(z) \, dz = -\int_\gamma f(z) \, dz$.

---

</details>

## 4. Propriétés de l'exponentielle complexe

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Analyse complexe
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $\exp : \mathbb{C} \to \mathbb{C}$ la fonction exponentielle complexe définie par $\exp(z) = \sum\limits_{n=0}^{\infty} \frac{z^n}{n!}$.
Cette fonction vérifie les propriétés suivantes :

1. Morphisme de groupes : $\exp$ est un morphisme du groupe additif $(\mathbb{C}, +)$ vers le groupe multiplicatif $(\mathbb{C}^*, \times)$. Autrement dit, pour tous $z, w \in \mathbb{C}$ :
$$\exp(z+w) = \exp(z)\exp(w)$$

2. Continuité : La fonction $\exp$ est continue sur $\mathbb{C}$.

3. Surjectivité : L'application $\exp : \mathbb{C} \to \mathbb{C}^*$ est surjective.

4. Non-injectivité : La fonction $\exp$ n'est pas injective. Elle est périodique de période $2i\pi$. Son noyau est :
$$\text{Ker}(\exp) = \{z \in \mathbb{C} \mid \exp(z) = 1\} = 2i\pi\mathbb{Z}$$

---

</details>

## 5. Indicatrice d'Euler

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Anneaux
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

On note $\varphi(n)$ le nombre d'entiers $k$ tels que $1 \le k < n$ et $\text{pgcd}(k, n) = 1$. La fonction $\varphi$ est appelée l'indicatrice d'Euler.

Le groupe $\mathbb{Z}/n\mathbb{Z}$ (et donc tout groupe cyclique d'ordre $n$) admet exactement $\varphi(n)$ générateurs.

On a la formule de Möbius :
$$ n = \sum\limits_{d|n} \varphi(d) $$

La fonction indicatrice d'Euler est multiplicative, au sens suivant : si $m, n \in \mathbb{N}^*$ sont deux entiers premiers entre eux, alors $\varphi(mn) = \varphi(m)\varphi(n)$.

Propriétés de calcul :
— Pour tout $p$ premier et $k \ge 1$, $\varphi(p^k) = p^{k-1}(p-1)$.
— Pour tout $n \ge 1$, si $n = \prod\limits_{i=1}^{r} p_i^{k_i}$ est la décomposition de $n$ en facteurs premiers, alors :
$$ \varphi(n) = \prod\limits_{i=1}^r p_i^{k_i-1} (p_i-1) $$
ou autrement dit :
$$ \frac{\varphi(n)}{n} = \prod\limits_{i=1}^r \left( 1 - \frac{1}{p_i} \right) $$

---

</details>

<br>

# 📚 Révisions pour le 03/12/2026

**1** Théorèmes

## 1. Critère de Bertrand

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Analyse réelle
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $\alpha, \beta \geq 0$. La série et l'intégrale suivantes convergent si et seulement si $\alpha > 1$ ou $\alpha = 1$ et $\beta > 1$.
$$\sum_{n=2}^{\infty} \frac{1}{n^{\alpha} (\log n)^{\beta}}$$
$$\int_{2}^{\infty} \frac{1}{x^{\alpha} (\log x)^{\beta}} dx$$

---

</details>

<br>

# 📚 Révisions pour le 04/12/2026

**10** Théorèmes

## 1. Propriété de la moyenne

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Analyse complexe
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $U$ un ouvert de $\mathbb{C}$, $z_0 \in U$, $r > 0$ tel que $\overline{D(z_0, r)} \subseteq U$. Soit $f : U \to \mathbb{C}$ une fonction holomorphe. Alors

$$f(z_0) = \frac{1}{2\pi} \int_0^{2\pi} f(z_0 + re^{i\theta}) d\theta$$

et

$$f(z_0) = \frac{1}{\pi r^2} \int_{D(z_0, r)} f(z) dz$$

---

</details>

## 2. Principe du maximum

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Analyse complexe
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $U$ un ouvert connexe de $\mathbb{C}$, $f : U \to \mathbb{C}$ une fonction holomorphe.

1. Si $|f|$ atteint un maximum local en un point $z_0 \in U$, alors $f$ est constante sur $U$.
2. Si de plus $U$ est borné et que $f$ est continue sur $\overline{U}$, alors $|f|$ atteint son maximum sur $\partial U$, ie
   $$\max_{z \in \overline{U}} |f(z)| = \max_{z \in \partial U} |f(z)|$$

---

</details>

## 3. Existence et unicité du développement en série de Laurent

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Analyse complexe
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $f$ holomorphe sur un anneau $A(z_0, r, R)$. Alors $f$ admet un unique développement en série de Laurent : il existe une unique suite $(a_n)_{n \in \mathbb{Z}}$ telle que
$$\forall z \in A(z_0, r, R), \quad f(z) = \sum\limits_{n = -\infty}^{+\infty} a_n (z - z_0)^n$$
De plus, les coefficients sont donnés par :
$$\forall n \in \mathbb{Z}, \quad a_n = \frac{1}{2i\pi} \int_{\mathcal{C}(z_0, r')} \frac{f(w)}{(w - z_0)^{n+1}} dw$$
pour n'importe quel $r' \in ]r, R[$, où $\mathcal{C}(z_0, r')$ est le cercle de centre $z_0$ et de rayon $r'$ orienté positivement.

---

</details>

## 4. Intégrale d'une fonction continue selon un chemin $C^1_pm$

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Analyse complexe
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $U$ un ouvert de $\mathbb{C}$ et $\gamma : [a,b] \to U$ un chemin de classe $C^1$ par morceaux. Soit $f : U \to \mathbb{C}$ une fonction continue. On définit l'intégrale de $f$ selon $\gamma$ par :
$$ \int_{\gamma} f(z) \, dz = \int_a^b f(\gamma(t)) \cdot \gamma'(t) \, dt $$

---

</details>

## 5. Indice d'un lacet

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Analyse complexe
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $\gamma : [a,b] \to \mathbb{C}$ un lacet de classe $C^1_{pm}$. Pour tout point $z \in \mathbb{C} \setminus \text{Im}(\gamma)$, on définit l'indice de $\gamma$ par rapport à $z$ par :
$$ \text{ind}_{\gamma}(z) = \frac{1}{2i\pi} \int_{\gamma} \frac{dw}{w-z} $$
L'application $\text{ind}_{\gamma} : \mathbb{C} \setminus \text{Im}(\gamma) \to \mathbb{C}$ est continue et à valeurs dans $\mathbb{Z}$.

---

</details>

## 6. Longueur d'un chemin

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Analyse complexe
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $U$ un ouvert de $\mathbb{C}$ et $\gamma : [a,b] \to U$ un chemin de classe $C^1$. La longueur du chemin $\gamma$ est définie par :
$$ Long(\gamma) = \int_a^b |\gamma'(t)| \, dt $$

---

</details>

## 7. Fonctions holomorphes et équations de Cauchy-Riemann

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Analyse complexe
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $U$ un ouvert de $\mathbb{C}$. On dit qu'une fonction $f : U \to \mathbb{C}$ est holomorphe sur $U$ si elle est $\mathbb{C}$-dérivable en tout point de $U$.

Soit $f : U \to \mathbb{C}$ une fonction. On écrit $f = P + iQ$ où $P, Q : U \to \mathbb{R}$ sont les parties réelle et imaginaire de $f$. On identifie $U$ à un ouvert de $\mathbb{R}^2$.
La fonction $f$ est holomorphe sur $U$ si et seulement si $P$ et $Q$ sont différentiables sur $U$ et vérifient les équations de Cauchy-Riemann :
$$ \frac{\partial P}{\partial x} = \frac{\partial Q}{\partial y} \quad \text{et} \quad \frac{\partial P}{\partial y} = -\frac{\partial Q}{\partial x} $$

---

</details>

## 8. Algorithme d'Euclide (étendu)

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Anneaux
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $A$ un anneau euclidien muni d'un stathme $\varphi$. L'algorithme d'Euclide permet de calculer un pgcd de deux éléments $a, b \in A$.
En effectuant des divisions euclidiennes successives :
$$ a = bq_1 + r_1, \quad \varphi(r_1) < \varphi(b) $$
$$ b = r_1 q_2 + r_2, \quad \varphi(r_2) < \varphi(r_1) $$
$$ r_1 = r_2 q_3 + r_3, \quad \varphi(r_3) < \varphi(r_2) $$
L'algorithme s'arrête lorsque le reste est nul. Le dernier reste non nul est un pgcd de $a$ et $b$.

L'algorithme d'Euclide étendu permet, en remontant les égalités ou en maintenant des suites de coefficients, de déterminer deux éléments $u, v \in A$ tels que :
$$ au + bv = \text{pgcd}(a, b) $$
Cette relation est appelée relation de Bézout.

---

</details>

## 9. Lemme de Gauss

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Anneaux
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $A$ un anneau principal.

Pour tous $a, b, c \in A$, si $a$ divise $bc$ et $\text{pgcd}(a, b) = 1$, alors $a$ divise $c$.

---

</details>

## 10. Générateurs et inversibles de $\mathbb{Z}/n\mathbb{Z}$

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Anneaux
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $n \ge 1$ et $k \in \mathbb{Z}$. On note $\bar{k}$ la classe de $k$ dans $\mathbb{Z}/n\mathbb{Z}$. Les assertions suivantes sont équivalentes :

1. $\bar{k}$ est un générateur du groupe ($\mathbb{Z}/n\mathbb{Z}$, +).
2. Il existe $d \in \mathbb{Z}$ tel que $d\bar{k} = \bar{1}$ dans $\mathbb{Z}/n\mathbb{Z}$ (on dit que $\bar{k}$ est inversible dans l'anneau $\mathbb{Z}/n\mathbb{Z}$).
3. $k$ et $n$ sont premiers entre eux.

---

</details>

<br>

# 📚 Révisions pour le 05/12/2026

**17** Théorèmes

## 1. Sous-groupes finis du groupe multiplicatif d'un corps

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Anneaux
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $k$ un corps (ou même un anneau intègre) et $G$ un sous-groupe fini de $(k^*, \times)$.
Alors $G$ est cyclique.
En particulier, le groupe des inversibles d'un corps fini est cyclique.

---

</details>

## 2. Idéal

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Anneaux
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $A$ un anneau commutatif. Une partie $I$ est un **idéal** de $A$ si :

$(i)$ $(I, +)$ est un sous-groupe de $(A, +)$

$(ii)$ $\forall a \in A, \forall x \in I, ax \in I$.

---

</details>

## 3. Théorème de Bézout

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Anneaux
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $A$ un anneau principal et $(a_i)_{i \in I}$ une famille d'éléments de $A$.
Si $d$ est un pgcd des $(a_i)$, alors il existe une famille $(u_i)_{i \in I}$ à support fini telle que :
$$ d = \sum_{i \in I} u_i a_i $$
Plus concrètement, pour tous $a, b \in A$, il existe $u, v \in A$ tels que :
$$ \text{pgcd}(a, b) = au + bv $$

---

</details>

## 4. Anneau, unitaire, commutatif, intègre, réduit

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Anneaux
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Un **anneau** $(A, +, \times)$ est un ensemble muni de deux lois de composition interne telles que :

$(i)$ $(A, +)$ est un groupe abélien

$(ii)$ $\times$ est associative

$(iii)$ $\times$ est distributive à gauche et à droite par rapport à $+$

- **Unitaire** : s'il possède un élément neutre pour $\times$ (noté $1_A$), tous les anneaux sont supposés unitaires pour le cours.
- **Commutatif** : si la loi $\times$ est commutative.
- **Intègre** : non réduit au singleton $\{0\}$ et $\forall x, y \in A, xy = 0 \implies x = 0 \text{ ou } y = 0$.
- **Réduit** : son seul élément nilpotent est 0 (i.e. $x^n = 0 \implies x = 0$).

---

</details>

## 5. Holomorphie des intégrales à paramètre

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Analyse complexe
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $U$ un ouvert de $\mathbb{C}$, $(E, \mathcal{A}, \mu)$ un espace mesuré et $f : U \times E \to \mathbb{C}$ telle que :

1. Pour $\mu$-presque tout $t \in E$, la fonction $z \mapsto f(z, t)$ est holomorphe sur $U$.
2. $\forall z \in U$, la fonction $t \mapsto f(z, t)$ est mesurable sur $E$.
3. $\exists \varphi : E \to \mathbb{R}_+$ intégrable telle que $\forall z \in U$, pour $\mu$-presque tout $t \in E$, $|f(z, t)| \leq \varphi(t)$.

Alors la fonction :
$$F(z) = \int_E f(z, t) \, d\mu(t)$$
est bien définie et holomorphe sur $U$ et on a $\forall k \in \mathbb{N}$, $\forall z \in U$ :
$$F^{(k)}(z) = \int_E \frac{\partial^k f}{\partial z^k}(z, t) \, d\mu(t)$$

---

</details>

## 6. Existence d'un élément maximal dans une famille d'idéaux

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Anneaux
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $A$ un anneau principal, $K \not ={\emptyset}$. Toute famille d'idéaux ${(I_\alpha)}_{\alpha \in K}$ de $A$ admet un idéal maximal pour l'inclusion.

En particulier, tout idéal propre de $A$ est contenu dans un idéal maximal.

---

</details>

## 7. Développement limité de l'exponentielle

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Analyse réelle
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Pour tout $x \in \mathbb{R}$, on a :
$$ e^x = \sum\limits_{k=0}^{\infty} \frac{x^k}{k!}$$

---

</details>

## 8. Développement en série de Laurent

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Analyse complexe
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Une série de Laurent est une série de fonctions s'écrivant
$$z \mapsto \sum\limits_{n \in \mathbb{Z}} a_n z^n := \sum\limits_{n=0}^{+\infty} a_n z^n + \sum\limits_{n=1}^{+\infty} a_{-n} z^{-n}$$
où $(a_n)_{n \in \mathbb{Z}} \in \mathbb{C}^{\mathbb{Z}}$. On dit que la série est convergente si les deux séries $\sum\limits_{n=0}^{+\infty} a_n z^n$ et $\sum\limits_{n=1}^{+\infty} a_{-n} z^{-n}$ convergent.

Si on note $R$ le rayon de convergence de la série entière $z \mapsto \sum\limits_{n=0}^{+\infty} a_n z^n$ et $1/r$ celui de la série entière $w \mapsto \sum\limits_{n=1}^{+\infty} a_{-n} w^n$, alors la série de Laurent $z \mapsto \sum\limits_{n \in \mathbb{Z}} a_n z^n$ converge dans l'anneau $A(0, r, R)$ où
$$A(z_0, r, R) := \{z \in \mathbb{C} \mid r < |z - z_0| < R\}$$
qui est non vide seulement si $R > r$.

En appliquant les résultats sur les séries entières à chacune de ces séries, on déduit que la convergence est normale sur tout anneau fermé $\overline{A}(0, r_1, r_2)$ tel que $r < r_1 < r_2 < R$, et que la somme d'une série de Laurent est holomorphe sur $A(0, r, R)$.

---

</details>

## 9. Définition, existence et unicité du pgcd

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Anneaux
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $a, b \in \mathbb{A}$ commutatif. On appelle un **pgcd** de $a$ et $b$ un élément $d \in \mathbb{A}$ tel que :

1. $d$ divise $a$ et $b$.
2. Pour tout $c \in \mathbb{A}$ qui divise $a$ et $b$, on a $c$ divise $d$.

On généralise cette notion à toute famille d'éléments de $\mathbb{A}$ : soit $(a_i)_{i \in I}$ une famille d'éléments de $\mathbb{A}$. On appelle un **pgcd** de la famille $(a_i)_{i \in I}$ un élément $d \in \mathbb{A}$ tel que :

1. $d$ divise tous les $a_i$.
2. Pour tout $c \in \mathbb{A}$ qui divise tous les $a_i$, on a $c$ divise $d$.

Si $\mathbb{A}$ est un anneau principal, alors pour toute famille $(a_i)_{i \in I}$ d'éléments de $\mathbb{A}$, il existe un pgcd de cette famille, et il est unique à multiplication par un élément inversible près.

En particulier, si $a, b \in \mathbb{A}$, il existe un pgcd de $a$ et $b$, et il est unique à multiplication par un élément inversible près.

Plus précisément, un élément $d \in \mathbb{A}$ est un pgcd des $(a_i)$ si et seulement si on a l'égalité d'idéaux $(d) = (a_i, i \in I)$.

---

</details>

## 10. Factorisation en irréductibles

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Anneaux
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $A$ un anneau principal. Pour tout $a \in A \setminus \{0\}$, il existe $u \in A^\times$ (un inversible) et $p_1, \dots, p_n \in A$ des éléments irréductibles tels que :
$$ a = u \prod\limits_{i=1}^n p_i $$
De plus, cette décomposition est unique à l'ordre près des facteurs et à multiplication près par des inversibles de $A$.

---

</details>

## 11. Théorème de dérivation d'une intégrale à paramètre

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Intégration de Lebesgue
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(E, \mathcal{A}, \mu)$ un espace mesuré et $I$ un intervalle de $\mathbb{R}$. Soit $f : E \times I \to \mathbb{C}$ telle que :

1. Pour tout $t \in I$, la fonction $x \mapsto f(x, t)$ est intégrable sur $E$.
2. Pour $\mu$-presque tout $x \in E$, la fonction $t \mapsto f(x, t)$ est dérivable (resp. $\mathcal{C}^1$) sur $I$.
3. Il existe $\varphi$ intégrable sur $E$ telle que pour tout $t \in I$ et $\mu$-presque tout $x \in E$, $|\frac{\partial f}{\partial t}(x, t)| \le \varphi(t)$.

Alors :
1. $F : t \mapsto \int_E f(x, t) dx$ est dérivable (resp. $\mathcal{C}^1$) sur $I$
2. $x \mapsto \frac{\partial f}{\partial t}(x, t)$ est intégrable sur $E$ pour tout $t \in I$
3. Pour tout $t \in I$ : $F'(t) = \int_E \frac{\partial f}{\partial t}(x, t) dx$


---

</details>

## 12. Développement limité du sinus

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Analyse réelle
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Pour tout $x \in \mathbb{R}$ :
$$ \sin(x) = \sum\limits_{k=0}^{\infty} (-1)^k \frac{x^{2k+1}}{(2k+1)!}$$

---

</details>

## 13. Théorème des résidus

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Analyse complexe
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $U$ un ouvert étoilé de $\mathbb{C}$ et $\{z_1, z_2, \dots, z_p\}$ un nombre fini de points de $U$ deux à deux distincts. Soit $f : U \setminus \{z_1, z_2, \dots, z_p\} \to \mathbb{C}$ holomorphe. Soit $\gamma$ un lacet $\mathcal{C}^1$ par morceaux à valeurs dans $U \setminus \{z_1, z_2, \dots, z_p\}$. Alors

$$\frac{1}{2i\pi} \int_\gamma f(z) dz = \sum\limits_{k=1}^p \text{Ind}_\gamma(z_k) \text{Res}(f, z_k)$$

---

</details>

## 14. Théorème de prolongement holomorphe

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Analyse complexe
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $U$ un ouvert de $\mathbb{C}$, $z_0 \in U$ et $f : U \setminus \{z_0\} \to \mathbb{C}$ une fonction holomorphe.

Si $f$ est bornée au voisinage de $z_0$, alors $f$ admet un prolongement holomorphe sur $U$.

---

</details>

## 15. Caractérisation de l'existance d'une primitive d'une fonction complexe continue

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Analyse complexe
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $U$ un ouvert de $\mathbb{C}$ et $f : U \to \mathbb{C}$ une fonction continue. Alors $f$ admet une primitive sur $U$ si et seulement si pour tout lacet $\gamma : [a,b] \to U$ de classe $C^1$ par morceaux, on a :
$$ \int_{\gamma} f(z) \, dz = 0 $$

---

</details>

## 16. Développement limité du logarithme

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Analyse réelle
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Pour tout $x \in ]-1, 1[$, on a :
$$ \ln(1+x) = \sum\limits_{k=0}^{\infty} (-1)^{k} \frac{x^{k+1}}{k+1}$$

---

</details>

## 17. Classification des singularités

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Analyse complexe
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $U$ un ouvert de $\mathbb{C}$, $z_0 \in U$ et $f : U \setminus \{z_0\} \to \mathbb{C}$ une fonction holomorphe. Seuls 3 cas sont possibles :

1. $f$ admet un prolongement holomorphe sur $U$. Dans ce cas, on dit que $z_0$ est une singularité **effaçable** de $f$.
2. $\lim_{z \to z_0} |f(z)| = +\infty$. Dans ce cas, il existe un entier $n \in \mathbb{N}^*$, $g$ holomorphe sur $U$ tels que :
   $$ \forall z \in U \setminus \{z_0\}, \text{ } f(z) = \frac{g(z)}{(z - z_0)^n} \text{ et } g(z_0) \neq 0 $$
    On dit que $z_0$ est un **pôle** d'ordre $n$ pour $f$.

3. L'image par $f$ de tout disque épointé $D(z_0, r) \setminus \{z_0\} \subset U$ est dense dans $\mathbb{C}$. Dans ce cas, on dit que $z_0$ est une singularité **essentielle** de $f$.

---

</details>

<br>

# 📚 Révisions pour le 06/12/2026

**20** Théorèmes

## 1. Théorème de Cauchy

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Groupes
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $G$ un groupe fini et $p$ un nombre premier divisant l'ordre de $G$.
Alors il existe un élément de $G$ d'ordre $p$.

---

</details>

## 2. Théorème de factorisation dans un groupe

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Groupes
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $\varphi : G \to H$ un morphisme de groupes et $N \triangleleft G$.

$N \subseteq \text{Ker}(\varphi)$ $\iff$ $\exists!$ morphisme de groupes $\bar{\varphi} : G/N \to H$ tel que $\varphi = \bar{\varphi} \circ \pi$, où $\pi : G \to G/N$ est la projection canonique, c'est-à-dire tel que le diagramme suivant commute :

<p align="center">
  <img src="data/img/dessins théorèmes/diagramme_groupes.png" width="300">
</p>

En particulier, si $N = \text{Ker}(\varphi)$, alors $\bar{\varphi}$ induit un **isomorphisme** :
$$G/\text{Ker}(\varphi) \simeq \text{Im}(\varphi)$$

---

</details>

## 3. Groupe

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Groupes
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Un **groupe** est un ensemble $G$ muni d'une loi de composition interne $\cdot : G \times G \to G$ vérifiant les axiomes suivants :

1. **Associativité** : $\forall x, y, z \in G$, $(x \cdot y) \cdot z = x \cdot (y \cdot z)$.
2. **Élément neutre** : Il existe un élément $e \in G$ tel que $\forall x \in G$, $e \cdot x = x \cdot e = x$.
3. **Inverse** : $\forall x \in G$, il existe un élément $x^{-1} \in G$ tel que $x \cdot x^{-1} = x^{-1} \cdot x = e$.

---

</details>

## 4. Simplicité de $\mathfrak{A}_n$

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Groupes
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

$\forall n \ge 5$, le groupe alterné $\mathfrak{A}_n$ est un groupe simple (il n'admet aucun sous-groupe distingué propre non trivial).

Ainsi, pour $n \ge 5$, le groupe symétrique $\mathfrak{S}_n$ n'admet aucun sous-groupe distingué propre non trivial autre que $\mathfrak{A}_n$.

---

</details>

## 5. Matrices de $O_2(\mathbb{R})$

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Algèbre linéaire
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(E, \langle \cdot, \cdot \rangle)$ un espace euclidien de dimension 2 orienté.

1. Les **rotations** (ou automorphismes orthogonaux directs) de $E$ ont pour matrice dans une base orthonormée directe :
   $$R_\theta = \begin{pmatrix} \cos(\theta) & -\sin(\theta) \\ \sin(\theta) & \cos(\theta) \end{pmatrix} \quad \text{avec } \theta \in \mathbb{R}$$
   Elles forment le groupe spécial orthogonal $SO_2(\mathbb{R})$.
2. Les **symétries orthogonales par rapport à une droite** (ou réflexions) ont pour matrice dans une base orthonormée directe :
   $$S_\theta = \begin{pmatrix} \cos(\theta) & \sin(\theta) \\ \sin(\theta) & -\cos(\theta) \end{pmatrix} \quad \text{avec } \theta \in \mathbb{R}$$
   Il s'agit de la symétrie par rapport à la droite vectorielle faisant un angle $\theta/2$ avec le premier vecteur de la base.
   Elles appartiennent à $O_2(\mathbb{R}) \setminus SO_2(\mathbb{R})$ et sont de déterminant $-1$.

---

</details>

## 6. p-groupe, p-sous-groupe, p-Sylow

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Groupes
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Un **p-groupe** est un groupe fini tel que : $|G| = p^n$ avec $n \ge 1$ et $p$ premier.

Un **p-sous-groupe** d'un groupe $G$ est un sous-groupe $H$ de $G$ tel que $|H| = p^m$ avec $m \ge 1$ et $p$ premier.

Un **p-sous-groupe de Sylow**, ou **p-Sylow** d'un groupe fini $G$ est un p-sous-groupe maximal de $G$, c'est-à-dire un p-sous-groupe $P$ tel que $|P| = p^n$ avec $p^n$ le plus grand facteur premier de l'ordre de $G$.

---

</details>

## 7. Sous-groupe engendré par une partie

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Groupes
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $G$ un groupe et $X \subset G$. Le **sous-groupe engendré par $X$**, noté $\langle X \rangle$, est le plus petit sous-groupe de $G$ contenant $X$.

$$ \langle X \rangle = \bigcap_{\substack{H \le G \\ X \subset H}} H $$

$$\langle X \rangle = \{x_1 \cdot x_2 \cdot \ldots \cdot x_n \mid n \in \mathbb{N}, x_i \in X \cup X^{-1}\}$$

---

</details>

## 8. Morphisme de groupes

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Groupes
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Un **morphisme de groupes** est une application $f : G \to H$ entre deux groupes $(G, \cdot)$ et $(H, *)$ telle que :
$$\forall x, y \in G, \quad f(x \cdot y) = f(x) * f(y)$$

De plus, on peut montrer que :
$$f(e_G) = e_H \quad \text{et} \quad f(x^{-1}) = f(x)^{-1} \quad \text{pour tout } x \in G.$$

On parle d'**isomorphisme**, d'**endomorphisme** ou d'**automorphisme** selon que $f$ est bijective, de $G$ dans lui-même, ou bijective de $G$ dans lui-même.

---

</details>

## 9. Conjugaison d'un cycle par un élément de $\mathfrak{S}_n$

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Groupes
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $\sigma \in \mathfrak{S}_n$ et $(i_1, i_2, \dots, i_k)$ un cycle de $\mathfrak{S}_n$. Alors :
$$\sigma (i_1, i_2, \dots, i_k) \sigma^{-1} = (\sigma(i_1), \sigma(i_2), \dots, \sigma(i_k))$$

---

</details>

## 10. Symétries orthogonales en dimension $n$

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Algèbre linéaire
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(E, \langle \cdot, \cdot \rangle)$ un espace euclidien de dimension $n$.
Un endomorphisme $u \in \mathcal{L}(E)$ est une **symétrie orthogonale** si $u^2 = \operatorname{id}_E$ et $u$ est un automorphisme orthogonal ($u \in O(E)$).

Cela équivaut à dire que $u$ est la symétrie par rapport à l'espace des points fixes $\operatorname{Ker}(u - \operatorname{id}_E)$ parallèlement à l'espace propre $\operatorname{Ker}(u + \operatorname{id}_E)$.
On a alors la décomposition : $E = \operatorname{Ker}(u - \operatorname{id}_E) \oplus^\perp \operatorname{Ker}(u + \operatorname{id}_E)$.

1. Si $\dim(\operatorname{Ker}(u + \operatorname{id}_E)) = 1$, $u$ est appelée une **réflexion** (ou symétrie hyperplane).
2. Si $u = -\operatorname{id}_E$, $u$ est la **symétrie centrale** par rapport à l'origine.

---

</details>

## 11. Théorème de structure des groupes abéliens finis

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Groupes
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Tout groupe abélien fini $G$ est isomorphe à un produit direct de groupes cycliques :
$$G \cong \mathbb{Z}/n_1\mathbb{Z} \times \mathbb{Z}/n_2\mathbb{Z} \times \dots \times \mathbb{Z}/n_k\mathbb{Z}$$
où $n_1 | n_2 | \dots | n_k$. La suite d'entiers $(n_1, \dots, n_k)$ est unique et ses éléments sont appelés les facteurs invariants de $G$.

---

</details>

## 12. Formule des classes

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Groupes
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $G$ un groupe agissant sur un ensemble $E$. Alors l'ensemble des orbites de $E$ sous l'action de $G$ forme une partition de $E$, et on a la formule suivante :
$$|E| = \sum_{x \in \mathcal{R}} |O_x|$$
où $\mathcal{R}$ est l'espace quotient, c'est-à-dire un ensemble de représentants des orbites de $E$ sous l'action de $G$.

---

</details>

## 13. Théorème de Lagrange

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Groupes
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $G$ un groupe fini et $H$ un sous-groupe de $G$.
Alors l'ordre de $H$ divise l'ordre de $G$ :
$$|G| = |H| \times [G:H]$$
où $[G:H]$ est l'indice de $H$ dans $G$ (le nombre de classes à gauche).

---

</details>

## 14. Décomposition d'une permutation

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Groupes
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Toute permutation $\sigma \in \mathfrak{S}_n$ peut s'écrire de manière unique (à l'ordre des cycles près) comme un produit de cycles disjoints :
$$\sigma = c_1 c_2 \dots c_k$$

---

</details>

## 15. 1er théorème d'isomorphisme pour les groupes

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Groupes
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soient $G, H$ deux groupes et $\varphi : G \to H$ un morphisme de groupes.
Alors $\text{Ker}(\varphi) \triangleleft G$, $\text{Im}(\varphi)$ est un sous-groupe de $H$, et $\varphi$ induit un isomorphisme de groupes :
$$\bar{\varphi} : G/\text{Ker}(\varphi) \xrightarrow{\sim} \text{Im}(\varphi)$$

---

</details>

## 16. Groupe de type fini, monogène, cyclique, simple

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Groupes
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Un groupe $G$ est dit **de type fini** s'il existe un ensemble fini $X \subset G$ tel que $G = \langle X \rangle$.

Un groupe $G$ est dit **monogène** s'il existe un élément $g \in G$ tel que $G = \langle g \rangle$.

Un groupe monogène fini est dit **cyclique**.

Un groupe $G$ est dit **simple** s'il est non trivial et n'admet aucun sous-groupe distingué propre non trivial.<br>
En particulier, tout groupe abélien simple est isomorphe à $\mathbb{Z}/p\mathbb{Z}$ avec $p$ premier.

---

</details>

## 17. Action de groupe, fidèle, transitive

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Groupes
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $G$ un groupe et $E$ un ensemble. Une action de $G$ sur $E$ est un morphisme de groupes
$$\rho : G \to \operatorname{Bij}(E)$$

L'action est dite **fidèle** si $\rho$ est injectif, c'est-à-dire si :
$$\operatorname{Ker}(\rho) = \{e_G\}$$

L'action est dite **transitive** si pour tout $x, y \in E$, il existe $g \in G$ tel que $\rho(g)(x) = y$.

---

</details>

## 18. Sous-groupe distingué/normal

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Groupes
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Un sous-groupe $N$ d'un groupe $G$ est dit **distingué** (ou **normal**) ie. $N \triangleleft G$ ssi l'une des conditions équivalentes suivantes est vérifiée :

1. $gNg^{-1} = N$ pour tout $g \in G$.
2. $gN = Ng$ pour tout $g \in G$.
3. Il existe un morphisme de groupes $f : G \to H$ tel que $N = \operatorname{Ker}(f)$.
4. Il existe une structure de groupe sur l'ensemble quotient $G/N$ compatible avec la loi de G, ie. la projection canonique $\pi : G \to G/N$ est un morphisme de groupes.

---

</details>

## 19. Éléments de torsion et sous-groupe de torsion

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Groupes
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $G$ un groupe. Un élément $g \in G$ est un **élément de torsion** si son ordre est fini, i.e. si $g^n = e$ pour un certain entier $n \ge 1$.

Si $G$ est abélien, l'ensemble des éléments de torsion de $G$ forme un sous-groupe de $G$, appelé le **sous-groupe de torsion** de $G$.

---

</details>

## 20. Générateurs de $\mathfrak{S}_n$ et $\mathfrak{A}_n$

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Groupes
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

1. Le groupe symétrique $\mathfrak{S}_n$ est engendré par les transpositions $(i, j)$. Il est aussi engendré par les transpositions élémentaires $(i, i+1)$.
2. Le groupe alterné $\mathfrak{A}_n$ est engendré par les 3-cycles $(i, j, k)$.

---

</details>

<br>

# 📚 Révisions pour le 07/12/2026

**2** Théorèmes

## 1. Sinus de la somme

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Analyse complexe
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soient $a, b \in \mathbb{C}$. On a :

Moyen mnémotechnique : "sico cosi coco - sisi"

$$\sin(a+b) = \sin(a)\cos(b) + \cos(a)\sin(b)$$

En particulier, pour $b=a$ :
$$\sin(2a) = 2\sin(a)\cos(a)$$

---

</details>

## 2. Composition de fonctions convexes

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Analyse réelle
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soient $I$ et $J$ deux intervalles de $\mathbb{R}$. Soit $f : I \to J$ et $g : J \to \mathbb{R}$ deux fonctions.
Si $f$ est convexe, $g$ est convexe et $g$ est croissante, alors $g \circ f$ est convexe sur $I$.

---

</details>

<br>

# 📚 Révisions pour le 08/12/2026

**1** Théorèmes

## 1. Théorème fondamental de l'algèbre (D'Alembert-Gauss)

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Analyse complexe
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Toute fonction polynomiale non constante à coefficients complexes admet au moins une racine complexe.

---

</details>

<br>

# 📚 Révisions pour le 09/12/2026

**5** Théorèmes

## 1. Caractérisation de l'égalité des idéaux engendrés par deux éléments

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Anneaux
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $A$ un anneau commutatif intègre, $a, b \in A$.
$$(a) = (b) \iff a \text{ et } b \text{ sont associés (i.e. } \exists u \in A^\times, a = ub)$$ 

---

</details>

## 2. Formule de changement de variable

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Intégration de Lebesgue
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $U, V$ deux ouverts de $\mathbb{R}^n$ et $\varphi: U \to V$ un $C^1$-difféomorphisme. 

En notant $J_\varphi(x)$ le jacobien de $\varphi$ en $x$, c'est à dire :

$$
J_\varphi(x) = \det(D\varphi(x)) = \det\left(\frac{\partial \varphi_i}{\partial x_j}(x)\right)_{1 \leq i,j \leq n}
$$

Alors pour toute fonction borélienne $f: V \to \mathbb{C}$, on a :

Si $f \geq 0$ ou $f \in L^1(V)$, alors
$$
\int_V f(y) \, dy = \int_U f(\varphi(x)) |J_\varphi(x)| \, dx
$$

De plus, $f \in L^1(V)$ si et seulement si $f \circ \varphi \cdot |J_\varphi| \in L^1(U)$, et dans ce cas, l'égalité précédente est vérifiée.

---

</details>

## 3. Règle de D'Alembert

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Analyse complexe
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $\sum a_n z^n$ une série entière avec $a_n \neq 0$ pour $n$ assez grand.
Si $\lim_{n \to \infty} \left|\frac{a_{n+1}}{a_n}\right| = \ell \in [0, +\infty]$, alors le rayon de convergence $R$ de la série est :
$$R = \frac{1}{\ell}$$
(avec la convention $1/0 = +\infty$ et $1/\infty = 0$).

---

</details>

## 4. Inégalité de Jensen

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Intégration de Lebesgue
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(X, \mathcal{A}, \mu)$ un espace mesuré de mesure 1 (espace de probabilités), $f: X \to I$ une fonction intégrable et $\varphi: I \to \mathbb{R}$ convexe.

Alors $\int_X f \, d\mu \in I$, et on a l'inégalité de Jensen :
$$
\varphi\left(\int_X f \, d\mu\right) \leq \int_X \varphi(f) \, d\mu
$$

où le membre de droite vaut potentiellement $+\infty$.

Pour simplifier, on peut supposer que $\varphi \circ f$ est intégrable, auquel cas l'inégalité est vérifiée avec des valeurs finies.

---

</details>

## 5. Espace $L^p$

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Intégration de Lebesgue
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $p \in [1, +\infty]$, $(X, \mathcal{A}, \mu)$ un espace mesuré et $\mathbb{K} = \mathbb{R}$ ou $\mathbb{C}$.

On définit l'espace $\mathcal{L}^p(X, \mathcal{A}, \mu) = \mathcal{L}^p(X) = \mathcal{L}^p(\mu)$ comme l'ensemble des fonctions mesurables $f: X \to \mathbb{K}$ telles que :

Si $p < +\infty$ :
$$
\|f\|_p = \left( \int_X |f|^p \, d\mu \right)^{1/p} < +\infty
$$

Si $p = +\infty$ :
$$
\|f\|_\infty = \inf\{M \geq 0 : |f| \leq M \text{ p.s.}\} < +\infty
$$

En quotientant $\mathcal{L}^p(X)$ par le sous-espace $N = \{f \in \mathcal{L}^p(X) : f = 0 \text{ p.s.}\}$, on obtient l'espace $L^p(X)$.

$(L^p(X), \|\cdot\|_p)$ est un espace de Banach, c'est -à-dire un espace vectoriel normé complet.

De plus, si $X$ est de mesure finie, on a l'inclusion $L^q(X) \subset L^p(X)$ pour tout $1 \leq p \leq q \leq +\infty$.

---

</details>

<br>

# 📚 Révisions pour le 11/12/2026

**12** Théorèmes

## 1. Inégalité de Cauchy-Schwarz

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Analyse réelle
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $n \in \mathbb{N}^*$. Pour tous réels $u_1, \ldots, u_n$ et $v_1, \ldots, v_n$, on a :

$$
\left(\sum_{i=1}^n u_i v_i\right)^2 \leq \left(\sum_{i=1}^n u_i^2\right) \left(\sum_{i=1}^n v_i^2\right)
$$

avec égalité si et seulement si les familles $(u_i)$ et $(v_i)$ sont proportionnelles.

<details>
<summary>Idées de preuve</summary>

---

1. Preuve par normalisation.
2. Preuve par le discriminant.
3. Preuve par récurrence.

</details>

---

</details>

## 2. Dimension d'un produit et d'un quotient d'espaces vectoriels

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Algèbre linéaire
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soient $E$ et $F$ deux espaces vectoriels sur un corps $\mathbb{k}$. Alors :

- $\dim(E \times F) = \dim(E) + \dim(F)$
- Si $F$ est un sous-espace vectoriel de $E$, alors $\dim(E/F) = \dim(E) - \dim(F)$.

---

</details>

## 3. Orbites, Stabilisateurs, Points fixes et propriétés

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Groupes
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $G$ un groupe agissant sur un ensemble $E$. Pour tout $x \in E$, on définit :

- L'**orbite** de $x$ sous l'action de $G$ :
  $$O_x = \{\rho(g)(x) \mid g \in G\}$$
- Le **stabilisateur** de $x$ dans $G$ :
  $$\operatorname{Stab}_x = \{g \in G \mid \rho(g)(x) = x\}$$
- L'ensemble des **points fixes** :
  $$E^G = \{x \in E \mid \forall g \in G, \rho(g)(x) = x\}$$

L'application suivante est une bijection :
$$\begin{aligned} f : G / \operatorname{Stab}_x &\to O_x \\ g \operatorname{Stab}_x &\mapsto \rho(g)(x) \end{aligned}$$
En particulier, si $G$ est un groupe fini, on a la relation :
$$|O_x| = [G : \operatorname{Stab}_x] = \frac{|G|}{|\operatorname{Stab}_x|}$$

Si $G$ est un p-groupe, alors $|E^G| \equiv |E| \mod p$.

---

</details>

## 4. Groupe orthogonal $O_n(\mathbb{R})$ et unitaire $U_n(\mathbb{C})$

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Algèbre linéaire
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Version matricielle : <br>$O_n(\mathbb{R}) = \{M \in GL_n(\mathbb{R}) \mid M^T M = I_n\}$
<br>$SO_n(\mathbb{R}) = \{M \in O_n(\mathbb{R}) \mid \det(M) = 1\}$
<br>$U_n(\mathbb{C}) = \{M \in GL_n(\mathbb{C}) \mid M^* M = I_n\}$
<br>$SU_n(\mathbb{C}) = \{M \in U_n(\mathbb{C}) \mid \det(M) = 1\}$

Version fonctionnelle : <br>$O(E) = \{f \in GL(E) \mid \forall x, y \in E, \langle f(x), f(y) \rangle = \langle x, y \rangle\}$
<br>$SO(E) = \{f \in O(E) \mid \det(f) = 1\}$
<br>$U(E) = \{f \in GL(E) \mid \forall x, y \in E, \langle f(x), f(y) \rangle = \langle x, y \rangle\}$
<br>$SU(E) = \{f \in U(E) \mid \det(f) = 1\}$

---

</details>

## 5. Formule de Burnside

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Groupes
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $G$ un groupe fini agissant sur un ensemble fini $E$. Alors le nombre d'orbites de $E$ sous l'action de $G$ est donné par la formule de Burnside :
$$\frac{1}{|G|} \sum_{g \in G} |E^g|$$
où $E^g = \{x \in E \mid g \cdot x = x\}$ est l'ensemble des points fixes de $g$.

---

</details>

## 6. Théorème de Weierstrass

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Analyse réelle
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $f : [a, b] \to \mathbb{R}$ une fonction continue sur le segment $[a, b]$. Alors $f$ est limite uniforme sur $[a, b]$ d'une suite de fonctions polynomiales. Autrement dit, pour tout $\varepsilon > 0$, il existe un polynôme $P \in \mathbb{R}[X]$ tel que :

$$
\sup_{x \in [a, b]} |f(x) - P(x)| \le \varepsilon
$$

---

</details>

## 7. Inégalité de la norme

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Fonctions vectorielles
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $f : [a, b] \to \mathbb{R}^n$ une fonction continue par morceaux. Alors :
$$\left\|\int_a^b f(t) dt\right\| \leq \int_a^b \|f(t)\| dt$$

<details>
<summary>Idée de preuve</summary>
Toute fonction continue sur un segment est limite uniforme de fonctions en escaliers.
</details>

---

</details>

## 8. Inégalité des accroissements finis

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Fonctions vectorielles
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $f : [a, b] \to \mathbb{R}^n$, $g : [a, b] \to \mathbb{R}$ deux fonctions $C^1$, telles que $\|f'(t)\| \le g'(t)$ pour tout $t \in [a, b]$. Alors :
$$\|f(b) - f(a)\| \le g(b) - g(a)$$

---

</details>

## 9. Formule de changement de variable

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Fonctions vectorielles
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $f : [a, b] \to \mathbb{R}^n$ une fonction continue, et soit $\varphi : [\alpha, \beta] \to [a, b]$ une fonction $C^1$. Alors :
$$\int_{\alpha}^{\beta} f(\varphi(t)) \varphi'(t) dt = \int_{\varphi(\alpha)}^{\varphi(\beta)} f(u) du$$

---

</details>

## 10. Caractérisation des sous-groupes de $(\mathbb{R}, +)$

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Analyse réelle
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $G$ un sous-groupe de $(\mathbb{R}, +)$. Alors :

- Soit il existe $\alpha \in \mathbb{R}^+$ tel que $G = \alpha \mathbb{Z}$ ($G$ est alors dit discret).
- Soit $G$ est dense dans $\mathbb{R}$.

---

</details>

## 11. Topologie de $GL_n(\mathbb{K})$

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Algèbre linéaire
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

### $GL_n(\mathbb{K})$ est ouvert

<details>
<summary>Voir plus</summary>

---

Soit $n \in \mathbb{N}^*$. L'ensemble $GL_n(\mathbb{K})$ est un ouvert de l'espace vectoriel normé $(\mathcal{M}_n(\mathbb{K}), \|\cdot\|)$.

En effet, l'application $\det : \mathcal{M}_n(\mathbb{K}) \to \mathbb{K}$ est continue et $GL_n(\mathbb{K}) = \det^{-1}(\mathbb{K}^*)$. Comme $\mathbb{K}^*$ est un ouvert de $\mathbb{K}$, son image réciproque par une application continue est un ouvert de $\mathcal{M}_n(\mathbb{K})$.

---

</details>

### $GL_n(\mathbb{K})$ est dense dans $\mathcal{M}_n(\mathbb{K})$

<details>
<summary>Voir plus</summary>

---

Soit $n \in \mathbb{N}^*$. Le groupe $GL_n(\mathbb{K})$ est dense dans $(\mathcal{M}_n(\mathbb{K}), \|\cdot\|)$.

Pour toute matrice $A \in \mathcal{M}_n(\mathbb{K})$, le polynôme $P(\lambda) = \det(A - \lambda I_n)$ n'est pas identiquement nul (le coefficient de $\lambda^n$ est $(-1)^n$), il admet donc un nombre fini de racines.

Ainsi, il existe $\varepsilon_0 > 0$ tel que pour tout $\varepsilon \in ]0, \varepsilon_0[$, $\det(A - \varepsilon I_n) \neq 0$, donc $A - \varepsilon I_n \in GL_n(\mathbb{K})$. On a alors $A - \varepsilon I_n \xrightarrow{\varepsilon \to 0} A$.

---

</details>

### $GL_n(\mathbb{K})$ est connexe par arcs ?

<details>
<summary>Voir plus</summary>

---

Soit $n \in \mathbb{N}^*$.

1. Le groupe $GL_n(\mathbb{C})$ est connexe par arcs.
2. Le groupe $GL_n(\mathbb{R})$ possède exactement deux composantes connexes par arcs :
   - $GL_n^+(\mathbb{R}) = \{M \in GL_n(\mathbb{R}) \mid \det(M) > 0\}$, qui contient la matrice identité $I_n$.
   - $GL_n^-(\mathbb{R}) = \{M \in GL_n(\mathbb{R}) \mid \det(M) < 0\}$.

En particulier, $GL_n(\mathbb{R})$ n'est pas connexe.

</details>

---

</details>

## 12. Théorème de Rolle

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Analyse réelle
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $f : [a, b] \to \mathbb{R}$ une fonction continue sur le segment $[a, b]$ ($a < b$) et dérivable sur l'intervalle ouvert $]a, b[$. Si $f(a) = f(b)$, alors il existe au moins un point $c \in ]a, b[$ tel que $f'(c) = 0$.

---

</details>

<br>

# 📚 Révisions pour le 12/12/2026

**14** Théorèmes

## 1. Théorème de la bijection

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Analyse réelle
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $f : I \to \mathbb{R}$ une fonction continue et strictement monotone sur un intervalle $I$ de $\mathbb{R}$. Alors :

1. $f$ réalise une bijection de $I$ sur l'intervalle $J = f(I)$.
2. La fonction réciproque $f^{-1} : J \to I$ est continue et possède le même sens de variation que $f$.

---

</details>

## 2. Corps de rupture

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Corps
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Un corps de rupture d'un polynôme $P \in K[X]$ irréductible est une extension de corps $L/K$ minimale sur laquelle $P$ a une racine.

Autrement dit, $L = K(\alpha)$ où $\alpha$ est une racine de $P$ dans $L$.

Tout polynôme irréductible $P \in K[X]$ admet un corps de rupture $K_P$ et $[K_P : K] = \deg(P)$.

De plus, deux corps de rupture $K(\alpha_1)$ et $K(\alpha_2)$ sont isomorphes comme $K$-algèbres, et il existe un unique isomorphisme de $K$-algèbre $\varphi : K(\alpha_1) \to K(\alpha_2)$ tel que $\varphi(\alpha_1) = \alpha_2$.

On pourrait parler d'un corps de rupture pour un polynôme non irréductible, mais il n'est pas unique à isomorphisme de $K$-algèbre près, et on ne peut pas maîtriser son degré sur $K$, deux corps de rupture pourraient d'ailleurs être de degrés différents.

---

</details>

## 3. Comparaison série-intégrale

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Analyse réelle
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $f : [0, +\infty[ \to \mathbb{R}$ une fonction continue, positive et décroissante.

- La série $\sum\limits_{n \ge 0} f(n)$ et l'intégrale $\int_0^{+\infty} f(t) \, dt$ sont de même nature.
- Si elles divergent, alors :
  $$
  \sum_{k=0}^n f(k) \underset{n \to +\infty}{\sim} \int_0^n f(t) \, dt
  $$
- De plus, la suite $\left(\sum\limits_{k=0}^n f(k) - \int_0^n f(t) \, dt\right)_{n \in \mathbb{N}}$ converge vers une limite finie.

---

</details>

## 4. Théorème des accroissements finis

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Analyse réelle
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $f : [a, b] \to \mathbb{R}$ une fonction continue sur le segment $[a, b]$ ($a < b$) et dérivable sur l'intervalle ouvert $]a, b[$. Alors il existe au moins un point $c \in ]a, b[$ tel que :

$$
f(b) - f(a) = f'(c)(b - a)
$$

---

</details>

## 5. Espace vectoriel

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Algèbre linéaire
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $k$ un corps et $(V,+,\cdot)$ un ensemble muni d'une loi de composition interne $+$ et d'une loi de composition externe $\cdot$. On dit que $V$ est un **espace vectoriel** sur $k$ si les conditions suivantes sont satisfaites :

1. $(V,+)$ est un groupe abélien.
2. Pour tout $v, w \in V$ et tout $\lambda, \mu \in k$, on a :
   - $\lambda \cdot (v + w) = \lambda \cdot v + \lambda \cdot w$
   - $(\lambda + \mu) \cdot v = \lambda \cdot v + \mu \cdot v$
   - $(\lambda \cdot \mu) \cdot v = \lambda \cdot (\mu \cdot v)$
   - $1 \cdot v = v$

---

</details>

## 6. Intégration des relations de comparaison

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Analyse réelle
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soient $f : [a, b[ \to \mathbb{R}$ et $g : [a, b[ \to \mathbb{R}^+$ deux fonctions continues par morceaux, où $b \in \mathbb{R} \cup \{+\infty\}$.

- **Si $g$ est intégrable sur $[a, b[$** :
  - Si $f(x) = O(g(x))$ au voisinage de $b$, alors $\int_x^b f(t) \, dt = \underset{x \to b}{O}\left(\int_x^b g(t) \, dt\right)$.
  - Si $f(x) = o(g(x))$ au voisinage de $b$, alors $\int_x^b f(t) \, dt = \underset{x \to b}{o}\left(\int_x^b g(t) \, dt\right)$.
  - Si $f(x) \sim g(x)$ au voisinage de $b$, alors $\int_x^b f(t) \, dt \underset{x \to b}{\sim} \int_x^b g(t) \, dt$.

- **Si $g$ n'est pas intégrable sur $[a, b[$** :
  - Si $f(x) = O(g(x))$ au voisinage de $b$, alors $\int_a^x f(t) \, dt = \underset{x \to b}{O}\left(\int_a^x g(t) \, dt\right)$.
  - Si $f(x) = o(g(x))$ au voisinage de $b$, alors $\int_a^x f(t) \, dt = \underset{x \to b}{o}\left(\int_a^x g(t) \, dt\right)$.
  - Si $f(x) \sim g(x)$ au voisinage de $b$, alors $\int_a^x f(t) \, dt \underset{x \to b}{\sim} \int_a^x g(t) \, dt$.

---

</details>

## 7. Critère d'Abel

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Analyse réelle
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soient $(a_n)_{n \in \mathbb{N}}$ et $(b_n)_{n \in \mathbb{N}}$ deux suites réelles. On suppose que :

1. La suite $(a_n)$ est à termes positifs et décroissante vers $0$.
2. La suite des sommes partielles $\left(\sum\limits_{k=0}^n b_k\right)_{n \in \mathbb{N}}$ est bornée.

Alors la série $\sum a_n b_n$ converge.

Pour les fonctions : soient $f : [0, +\infty[ \to \mathbb{R}$ une fonction de classe $\mathcal{C}^1$ décroissante vers $0$ et $g : [0, +\infty[ \to \mathbb{R}$ une fonction continue telle que la fonction $G : x \mapsto \int_0^x g(t) \, dt$ soit bornée sur $[0, +\infty[$.

Alors l'intégrale $\int_0^{+\infty} f(t) g(t) \, dt$ converge.

---

</details>

## 8. Formule de Leibniz

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Analyse réelle
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soient $n \in \mathbb{N}^*$ et $f, g$ deux fonctions $n$ fois dérivables sur un intervalle $I$ de $\mathbb{R}$. Alors la fonction $fg$ est $n$ fois dérivable sur $I$ et pour tout $x \in I$ :

$$
(fg)^{(n)}(x) = \sum_{k=0}^n \binom{n}{k} f^{(k)}(x) g^{(n-k)}(x)
$$

---

</details>

## 9. Limites supérieure et inférieure

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Analyse réelle
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(u_n)_{n \in \mathbb{N}}$ une suite réelle bornée. On définit :

- La **limite supérieure** de la suite $(u_n)$ par :

  $$
  \underset{n \to \infty}{\limsup} (u_n) = \lim_{n \to \infty} \left( \sup_{k \ge n} u_k \right)
  $$

- La **limite inférieure** de la suite $(u_n)$ par :
  $$
  \underset{n \to \infty}{\liminf} (u_n) = \lim_{n \to \infty} \left( \inf_{k \ge n} u_k \right)
  $$

On les note respectivement $\underset{n \to \infty}{\overline{\lim}} u_n$ et $\underset{n \to \infty}{\underline{\lim}} u_n$.

La suite $(u_n)$ converge dans $\mathbb{R}$ si et seulement si $\underset{n \to \infty}{\limsup} (u_n) = \underset{n \to \infty}{\liminf} (u_n)$.

---

</details>

## 10. Théorème fondamental de l'analyse

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Analyse réelle
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $f : [a, b] \to \mathbb{R}$ une fonction continue sur le segment $[a, b]$. Soit $x_0 \in [a, b]$. La fonction $F : [a, b] \to \mathbb{R}$ définie par :

$$
F(x) = \int_{x_0}^x f(t) \, dt
$$

est l'unique primitive de $f$ sur $[a, b]$ qui s'annule en $x_0$. Elle est de classe $\mathcal{C}^1$ sur $[a, b]$ et pour tout $x \in [a, b]$, $F'(x) = f(x)$.

---

</details>

## 11. Sommation des relations de comparaison

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Analyse réelle
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soient $(u_n)$ une suite réelle et $(v_n)$ une suite de réels positifs.

- **Cas où la série $\sum v_n$ converge** :
  - Si $u_n = O(v_n)$, alors $\sum\limits_{k=n+1}^{\infty} u_k = \underset{n \to \infty}{O}\left(\sum\limits_{k=n+1}^{\infty} v_k\right)$.
  - Si $u_n = o(v_n)$, alors $\sum\limits_{k=n+1}^{\infty} u_k = \underset{n \to \infty}{o}\left(\sum\limits_{k=n+1}^{\infty} v_k\right)$.
  - Si $u_n \sim v_n$, alors $\sum\limits_{k=n+1}^{\infty} u_k \underset{n \to \infty}{\sim} \sum\limits_{k=n+1}^{\infty} v_k$.

- **Cas où la série $\sum v_n$ diverge** :
  - Si $u_n = O(v_n)$, alors $\sum\limits_{k=0}^{n} u_k = \underset{n \to \infty}{O}\left(\sum\limits_{k=0}^{n} v_k\right)$.
  - Si $u_n = o(v_n)$, alors $\sum\limits_{k=0}^{n} u_k = \underset{n \to \infty}{o}\left(\sum\limits_{k=0}^{n} v_k\right)$.
  - Si $u_n \sim v_n$, alors $\sum\limits_{k=0}^{n} u_k \underset{n \to \infty}{\sim} \sum\limits_{k=0}^{n} v_k$.

---

</details>

## 12. Approximation uniforme de fonctions continues par des fonctions en escaliers

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Fonctions vectorielles
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $E$ un $\mathbb{R}$-espace vectoriel normé. Soit $f : [a, b] \to E$ une fonction continue. Alors, $f$ peut être approchée uniformément par des fonctions en escaliers.

Autrement dit, pour tout $\epsilon > 0$, il existe une fonction en escaliers $g : [a, b] \to E$ telle que :
$$\sup_{t \in [a, b]} \|f(t) - g(t)\| < \epsilon$$

<details>
<summary>Idée de preuve</summary>

---

Théorème de Heine : toute fonction continue sur un segment est uniformément continue.

</details>

---

</details>

## 13. Inégalité des accroissements finis

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Analyse réelle
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $f : [a, b] \to \mathbb{R}$ une fonction continue sur le segment $[a, b]$ ($a < b$) et dérivable sur $]a, b[$. On suppose qu'il existe $M \in \mathbb{R}^+$ tel que pour tout $t \in ]a, b[$, $|f'(t)| \le M$. Alors pour tout $x, y \in [a, b]$ :

$$
|f(x) - f(y)| \leq M |x - y|
$$

---

</details>

## 14. Sous-espace vectoriel

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Algèbre linéaire
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $V$ un espace vectoriel sur $k$. Un sous-ensemble $W$ de $V$ est un **sous-espace vectoriel** de $V$ si les conditions suivantes sont satisfaites :

1. $W$ est non vide.
2. Pour tout $v, w \in W$, on a $v + w \in W$.
3. Pour tout $v \in W$ et tout $\lambda \in k$, on a $\lambda \cdot v \in W$.

Ceci équivaut à :

1. $0 \in W$.
2. $\forall \lambda \in k, \forall v, w \in W, \lambda v + w \in W$.

---

</details>

<br>

# 📚 Révisions pour le 14/12/2026

**1** Théorèmes

## 1. Formule de Taylor avec reste intégral

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Analyse réelle
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $f \in \mathcal{C}^{n+1}(I, E)$. Soient $a, b \in I$.
Alors :
$$f(b) = \sum_{k=0}^n \frac{f^{(k)}(a)}{k!} (b-a)^k + \int_a^b \frac{(b-t)^n}{n!} f^{(n+1)}(t) dt$$

---

</details>

<br>

# 📚 Révisions pour le 15/12/2026

**1** Théorèmes

## 1. Inégalité de Hadamard

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Analyse numérique
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $A \in M_n(\mathbb{C})$. On écrit $A = (C_1, \ldots, C_n)$ où $C_i$ est la $i$-ème colonne de $A$. Alors on a l'inégalité suivante :

$$
|\det(A)| \leq \prod_{i=1}^{n} \|C_i\|_2
$$

<details>
<summary>Idée de preuve</summary>

---

1. Orthogonaliser les colonnes de $A$ par la méthode de Gram-Schmidt.

On obtient des vecteurs colonnes orthogonaux $C_1', \ldots, C_n'$ avec $\|C_i'\|_2 \leq \|C_i\|_2$ pour tout $i$, car ce sont les projetés orthogonaux des colonnes originales.

En effet : $C_i' = \pi_{F_i}(C_i)$ avec $F_i = \text{Vect}(C_1, \ldots, C_{i-1})^{\perp}$.

$C_i = C_i - \pi_{F_i}(C_i) + \pi_{F_i}(C_i) \in F_i^{\perp} \oplus F_i$

d'où $\|C_i\|_2^2 = \|C_i - \pi_{F_i}(C_i)\|_2^2 + \|\pi_{F_i}(C_i)\|_2^2 \geq \|C_i - \pi_{F_i}(C_i)\|_2^2 = \|C_i'\|_2^2$.

2. Calculer le déterminant de la matrice orthogonalisée $A' = (C_1', \ldots, C_n')$ en passant par $A^*A$ :

$|\det(A')| = \sqrt{\det(A^*A)} = \prod_{i=1}^{n} \|C_i'\|_2 \leq \prod_{i=1}^{n} \|C_i\|_2$ (déterminant d'une matrice diagonale)

</details>

---

</details>

<br>

# 📚 Révisions pour le 16/12/2026

**20** Théorèmes

## 1. Structure des corps finis

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Corps
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Un corps fini $\mathbb{F}_q$ de cardinal q est nécessairement de caractéristique p, où p est un nombre premier.

On en déduit que $\mathbb{F}_q$ est un $\mathbb{F}_p$-espace vectoriel de dimension finie $n$, puis $q = p^n$. On écrit $\mathbb{F}_q = \mathbb{F}_{p^n}$.

Un tel corps est nécessairement un corps de décomposition de $X^{p^n} - X$ sur $\mathbb{F}_p$. Il est donc unique à isomorphisme près.<br>

De plus, un tel corps est nécessairement égal à  $\mathbb{F}_p[X]/(f)$, où $f$ est un polynôme irréductible de degré $n$ sur $\mathbb{F}_p$.

De plus, pour tout premier $p$ et tout $n \geq 1$, il existe un corps fini $\mathbb{F}_{p^n}$ de cardinal $p^n$ : il suffit de considérer un corps de décomposition de $X^{p^n} - X$ sur $\mathbb{F}_p$ et de se rendre compte que les racines du polynômes forment elles-mêmes un corps grâce au morphisme de Frobenius $x \mapsto x^q$. Ainsi, on obtient un corps fini $\mathbb{F}_{p^n}$ de cardinal $p^n$.

Pour $p$ premier et $n, m \geq 1$, $\mathbb{F}_{p^n} \subset \mathbb{F}_{p^m}$ si et seulement si $n$ divise $m$.

---

</details>

## 2. Endomorphismes / Matrices symétriques (définis) positifs

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Espaces vectoriels normés
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(E, \langle \cdot, \cdot \rangle)$ un espace préhilbertien et $u \in \mathcal{L}(E)$ symétrique.

On dit que $u$ est symétrique positif si pour tout $x \in E$, on a :
$$ \langle u(x), x \rangle \ge 0 $$
Cet ensemble est noté $\mathcal{S}^{+}(E)$.

On dit que $u$ est symétrique défini positif si pour tout $x \in E \setminus \{0\}$, on a :
$$ \langle u(x), x \rangle > 0 $$
Cet ensemble est noté $\mathcal{S}^{++}(E)$.

Version matricielle :

Soit $A \in \mathcal{M}_n(\mathbb{R})$ symétrique. On dit que $A$ est symétrique positif si pour tout $X \in \mathbb{R}^n$, on a :
$$ X^T A X \ge 0 $$
Cet ensemble est noté $\mathcal{S}^{+}_n(\mathbb{R})$.

On dit que $A$ est symétrique défini positif si pour tout $X \in \mathbb{R}^n \setminus \{0\}$, on a :
$$ X^T A X > 0 $$
Cet ensemble est noté $\mathcal{S}^{++}_n(\mathbb{R})$.

---

</details>

## 3. Existence d'un PPCM et d'un PGCD

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Corps
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $A$ un anneau intègre, $a, b \in A \setminus\{0\}$,

S'il existe un PPCM de $a$ et $b$, alors il existe un PGCD de $a$ et $b$ et on a l'égalité suivante à un inversible près :
$$
\text{PPCM}(a, b) \cdot \text{PGCD}(a, b) = a \cdot b
$$

La réciproque est fausse, exemple : $K[X^2, X^3]$ avec $K$ un corps.

Dans un anneau factoriel, tout couple d'éléments non nuls admet un PPCM et un PGCD.

---

</details>

## 4. Irréductibles de $A[X]$

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Corps
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Les irréductibles de $A[X]$ sont :
1. Les irréductibles de $A$.
2. Les polynômes $P \in A[X]$ primitifs de degré au moins 1 irréductibles dans $\operatorname{Frac}(A)[X]$.

---

</details>

## 5. Théorème de Gershgorin

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Analyse numérique
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $A \in M_n(\mathbb{C})$. On peut localiser les valeurs propres de $A$ de la façon suivantes :

$$ r_i = \sum_{j \neq i} |a_{ij}|, \quad D_i = D(a_{ii}, r_i)$$

Alors
$$ \operatorname{Sp}(A) \subseteq \bigcup_{i=1}^{n} D_i.$$

---

</details>

## 6. Polynômes symétriques

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Corps
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $A$ un anneau commutatif unitaire. Un polynôme $P \in A[X_1, \ldots, X_n]$ est dit symétrique si pour tout $\sigma \in S_n$, on a :
$$
P(X_{\sigma(1)}, \ldots, X_{\sigma(n)}) = P(X_1, \ldots, X_n)
$$

On peut aussi les voir comme les points fixes de l'action de $S_n$ sur $A[X_1, \ldots, X_n]$ :

$$
\rho : S_n \to \text{Bij}(A[X_1, \ldots, X_n]), \quad \sigma \mapsto (P(X_1, \ldots, X_n) \mapsto P(X_{\sigma(1)}, \ldots, X_{\sigma(n)}))
$$

Structure : en définissant les polynômes élémentaires $e_k$ par :
$$
e_k(X_1, \ldots, X_n) = \sum_{1 \le i_1 < \ldots < i_k \leq n} X_{i_1} \cdots X_{i_k}
$$
on obtient que $A[X_1, \ldots, X_n]^{S_n} = A[e_1, \ldots, e_n]$.

---

</details>

## 7. Clôture algébrique de $\mathbb{F}_p$

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Corps
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $p$ un nombre premier.
$$
\overline{\mathbb{F}_p} = \bigcup_{n \geq 1} \mathbb{F}_{p^{n!}}
$$

---

</details>

## 8. Critère d'Eisenstein

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Corps
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $A$ un anneau factoriel, $f = \sum_{i=0}^n a_i X^i \in A[X]$ de degré $n \geq 1$ et $p$ un élément irréductible de $A$.

Si les trois conditions suivantes sont vérifiées, alors f est irréductible dans $K[X]$ :
1. $p \mid a_i$ pour tout $i < n$.
2. $p \nmid a_n$.
3. $p^2 \nmid a_0$.

De plus, si $f$ est primitif, alors $f$ est irréductible dans $A[X]$.

---

</details>

## 9. Isométries vectorielles et caractérisations

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Espaces vectoriels normés
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(E, \langle \cdot, \cdot \rangle)$ un espace euclidien, et $u : E \to E$ une application. On a l'équivalence entre :

1. $\forall x, y \in E, \langle u(x), u(y) \rangle = \langle x, y \rangle$
2. $u \text{ est linéaire et } \forall x \in E, \|u(x)\| = \|x\|$
3. $u(0) = 0 \text{ et } \forall x, y \in E, \|u(x) - u(y)\| = \|x - y\|$

On dit que $u$ est une isométrie vectorielle, ou un automorphisme orthogonal.

Dans ce cas, $u^{-1}$ est également une isométrie vectorielle. On a la caractérisation suivante :

$u$ est une isométrie vectorielle $\iff$ l'image par $u$ d'une base orthonormée est une base orthonormée.

Version matricielle :

Soit $A \in \mathcal{M}_n(\mathbb{R})$ la matrice de $u$ dans une base orthonormée. On a l'équivalence suivante : $u$ est une isométrie vectorielle $\iff$ $A^T A = I_n$.

On note $O_n(\mathbb{R})$ l'ensemble des matrices orthogonales. C'est un groupe pour la multiplication des matrices.

On note $O(E)$ l'ensemble des isométries vectorielles de $E$. C'est un groupe pour la composition des applications.

---

</details>

## 10. Application linéaire duale / transposée

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Algèbre linéaire
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $E$ et $F$ deux $\mathbb{K}$-espaces vectoriels et soit $u \in \mathcal{L}(E,F)$. L'application linéaire duale (ou transposée) de $u$ est l'application linéaire $u^* := {}^{\mathcal{t}}u \in \mathcal{L}(F^*,E^*)$ définie par :
$$u^*(g) = g \circ u \quad \text{pour tout }g \in F^*$$
C'est un morphisme de $\mathbb{K}$-espaces vectoriels. De plus, si $E$ et $F$ sont de dimension finie, alors $\operatorname{Mat}_{B^*,C^*}(u^*) = \operatorname{Mat}_{C,B}(u)^T$ pour toutes bases $B$ de $E$ et $C$ de $F$.

---

</details>

## 11. Formule de Taylor

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Corps
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit A un anneau intègre, $n \geq 1$ et $f \in A[X]$ de degré au plus $n$. Si $car(A) = 0$ ou $car(A) > n$, alors pour tout $a \in A$, on a l'égalité suivante dans $A[X]$ :
$$
f(X) = \sum_{k=0}^{n} \frac{f^{(k)}(a)}{k!} (X-a)^k
$$

Pour écrire cette formule, on a remarqué que $k! \mid f^{(k)}(a)$ dans $A$ pour tout $k \leq n$.

---

</details>

## 12. Formule de changement de base

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Algèbre linéaire
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $u \in \mathcal{L}(E,F)$ et soient $B$ et $B'$ deux bases de $E$, et $C$ et $C'$ deux bases de $F$. Alors, on a la formule de changement de base suivante :

$$\operatorname{Mat}_{C',B'}(u) = P_{C \to C'} \operatorname{Mat}_{C,B}(u) P_{B' \to B} = P_{C',C} \operatorname{Mat}_{C,B}(u) P_{B,B'}$$

---

</details>

## 13. Intégrité de $A[X]$

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Corps
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $A$ un anneau commutatif unitaire. On a l'équivalence entre les assertions suivantes :

1. $A$ est intègre.
2. $A[X]$ est intègre.
3. $A[X_1, \ldots, X_n]$ est intègre pour tout $n \geq 1$.

---

</details>

## 14. Orthogonal de la somme, somme des orthogonaux

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Espaces vectoriels normés
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(E, \langle \cdot, \cdot \rangle)$ un espace préhilbertien et $F, G$ deux sous-espaces vectoriels de $E$.
$$ (F + G)^{\perp} = F^{\perp} \cap G^{\perp} $$
$$ F^{\perp} + G^{\perp} \subset (F \cap G)^{\perp} $$
Si $E$ est de dimension finie, on a l'égalité $F^{\perp} + G^{\perp} = (F \cap G)^{\perp}$.

---

</details>

## 15. Ecriture en irréductible de $X^{q^n} - X$ dans $\mathbb{F}_q[X]$

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Corps
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $q = p^n$ et $m \geq 1$. Alors, on a l'égalité suivante dans $\mathbb{F}_q[X]$ :
$$
X^{q^m} - X = \prod_{d \mid m} \prod_{f \in \mathcal{I}_d} f
$$
où $\mathcal{I}_d$ est l'ensemble des polynômes irréductibles de degré $d$ sur $\mathbb{F}_q$.

---

</details>

## 16. Base duale

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Algèbre linéaire
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $E$ un $\mathbb{K}$-espace vectoriel de dimension finie et soit $B = (e_1, e_2, \ldots, e_n)$ une base de $E$. La base duale de $B$ est la base $B^* = (e_1^*, e_2^*, \ldots, e_n^*)$ de $E^*$ définie par :
$$e_i^*(e_j) = \delta_{ij} \quad \text{pour tout } i,j \in \{1,2,\ldots,n\}$$
En particulier, si $B$ est une base de $E$, alors $B^*$ est une base de $E^*$ et $\dim(E^*) = \dim(E)$.

---

</details>

## 17. Anneau factoriel

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Corps
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $A$ un anneau intègre. On dit que $A$ est factoriel si tout élément non nul de $A$ s'écrit de manière unique à un inversible près comme un produit fini d'éléments irréductibles.

La propriété d'unicité est équivalente au lemme de Gauss : si $p$ est irréductible et $p \mid ab$, alors $p \mid a$ ou $p \mid b$.

Les assertions suivantes sont équivalentes :
1. $A$ est factoriel
2. $A[X]$ est factoriel.
3. $A[X_1, \ldots, X_n]$ est factoriel pour tout $n \geq 1$.

---

</details>

## 18. Polynôme homogène

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Corps
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $A$ un anneau commutatif unitaire. Un polynôme $P \in A[X_1, \ldots, X_n]$ est dit homogène de degré $d$ si tous ses monômes sont de degré total $d$.

Ceci équivaut à :
$$
P(\lambda X_1, \ldots, \lambda X_n) = \lambda^d P(X_1, \ldots, X_n) \text{ dans } A[X_1, \ldots, X_n, \lambda]
$$

1. Tout polynôme $P \in A[X_1, \ldots, X_n]$ s'écrit de manière unique comme une somme finie de polynômes homogènes :
$$
P = \sum_{d \geq 0} P_d
$$
où $P_d \in A[X_1, \ldots, X_n]_d$.

2. Pour $K$ un corps, l'ensemble des polynômes homogènes de degré $d$ dans $K[X_1, \ldots, X_n]$ est un sous-espace vectoriel de $K[X_1, \ldots, X_n]$ noté $K[X_1, \ldots, X_n]_d$. Il est de dimension $\binom{n+d-1}{d}$ sur $K$.

---

</details>

## 19. Rayon spectral

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Analyse numérique
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $A \in M_n(\mathbb{C})$. Le rayon spectral de $A$, noté $\rho(A)$, est défini comme le maximum des valeurs absolues des valeurs propres de $A$ :
$$  \rho(A) = \max \{ |\lambda| : \lambda \text{ est une valeur propre de } A \}.$$

$\operatorname{N}$ désigne une norme subordonnée à une norme quelconque sur $\mathbb{C}^n$.<br>

On a les propriétés suivantes :
1. $\rho(A) \leq \operatorname{N}(A)$
2. $\forall \epsilon > 0, \exists \text{ une norme subordonnée } \operatorname{N}_{A,\epsilon} \text{ telle que } \rho(A) \leq \operatorname{N}_{A,\epsilon}(A) < \rho(A) + \epsilon.$
3. $A^k \to 0$ quand $k \to \infty$ ssi $\rho(A) < 1$.
4. $\operatorname{N}(A^k)^{1/k} \to \rho(A)$ quand $k \to \infty$.

---

</details>

## 20. Caractérisation polynôme à racines simples

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Corps
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $A$ un anneau commutatif, et $P \in A[X]$ un polynôme. Sous réserve d'existence du PGCD, on a l'équivalence suivante :
1. $P$ est à racines simples
2. PGCD$(P, P') = 1$.

---

</details>

<br>

# 📚 Révisions pour le 18/12/2026

**2** Théorèmes

## 1. Convergence simple d'une suite de fonctions

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Fonctions vectorielles
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $X$ un ensemble et $(E, \|\cdot\|)$ un espace vectoriel normé. Soit $(f_n)_{n \in \mathbb{N}}$ une suite de fonctions de $X$ vers $E$. On dit que la suite $(f_n)$ converge simplement vers une fonction $f : X \to E$ si :
$$\forall x \in X, f_n(x) \xrightarrow[n \to \infty]{} f(x)$$

---

</details>

## 2. Structure de $(\mathbb{Z}/n\mathbb{Z})^{\times}$

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Groupes
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $\alpha \geq 1$ entier. On étudie la structure du groupe multiplicatif $(\mathbb{Z}/n\mathbb{Z})^{\times}$ grâce au théorème des restes chinois.

1. $(\mathbb{Z}/2^{\alpha}\mathbb{Z})^{\times} \cong \mathbb{Z}/2\mathbb{Z} \times \mathbb{Z}/2^{\alpha-2}\mathbb{Z}$ si $\alpha \geq 2$, et $(\mathbb{Z}/2\mathbb{Z})^{\times} \cong \{1\}$ si $\alpha = 1$.
2. $(\mathbb{Z}/p^{\alpha}\mathbb{Z})^{\times} \cong \mathbb{Z}/(p-1)p^{\alpha-1}\mathbb{Z}$ si $p$ est impair.

Ainsi, $(\mathbb{Z}/n\mathbb{Z})^{\times}$ est cyclique si et seulement si $n = 1, 2, 4, p^{\alpha}$ ou $2p^{\alpha}$ avec $p$ impair premier et $\alpha \geq 1$.

<details>
<summary>Idée de preuve</summary>

---

Pour $n = 2^{\alpha}$, on regarde l'ordre de 3, et on montre que c'est $2^{\alpha-2}$ si $\alpha \geq 3$. Puis on construit l'isomorphisme suivant : $\mathbb{Z}/2\mathbb{Z} \times \mathbb{Z}/2^{\alpha-2}\mathbb{Z} \to (\mathbb{Z}/2^{\alpha}\mathbb{Z})^{\times}$, $(x, y) \mapsto -(1)^x3^y$.

Pour $n = p^{\alpha}$ avec $p$ impair, on regarde l'ordre de $g$, un générateur de $(\mathbb{Z}/p\mathbb{Z})^{\times}$, et on montre que c'est un multiple de $(p-1)$, on en extrait un élément d'ordre $(p-1)$. Ensuite on montre que l'ordre de $1+p$ est $p^{\alpha-1}$. En prenant le produit de ces deux éléments, on obtient un élément d'ordre $(p-1)p^{\alpha-1}$, ce qui conclut.

</details>

---

</details>

<br>

# 📚 Révisions pour le 19/12/2026

**19** Théorèmes

## 1. Forme réduite des endomorphismes anti-symétriques

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Espaces vectoriels normés
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(E, \langle \cdot, \cdot \rangle)$ un espace euclidien et $u \in \mathcal{L}(E)$ un endomorphisme anti-symétrique.
On note $J = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$.

Il existe une base orthonormée de $E$ dans laquelle la matrice de $u$ est une matrice diagonale par blocs de la forme :

$$ \operatorname{Mat}(u) = \begin{pmatrix}
\lambda_1 J & & & (0) \\
& \ddots & & \\
& & \lambda_p J & \\
(0) & & & 0_{n-2p}
\end{pmatrix} $$

où $p \in \mathbb{N}$ tel que $2p \leq \dim(E)$, $\lambda_1, \dots, \lambda_p$ sont des réels strictement positifs, et $0_{n-2p}$ désigne le bloc carré nul de taille $(n-2p) \times (n-2p)$.

---

</details>

## 2. Injection canonique de bidualité

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Algèbre linéaire
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $E$ un $\mathbb{K}$-espace vectoriel. L'application canonique de bidualité est l'application linéaire $\varphi : E \to E^{**}$ définie par :
$$\varphi(x)(f) = f(x) \quad \text{pour tout } x \in E \text{ et } f \in E^*$$
C'est un morphisme de $\mathbb{K}$-espaces vectoriels.<br>De plus, si $E$ est de dimension finie, alors $\varphi$ est un isomorphisme.

---

</details>

## 3. Calcul du produit scalaire dans une base, matrice de Gram

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Espaces vectoriels normés
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(E, \langle \cdot, \cdot \rangle)$ un espace préhilbertien et $(e_1, \ldots, e_n)$ une base de $E$. Alors pour tous $x, y \in E$ :
$$ x = \sum_{i=1}^{n} x_i e_i, \quad y = \sum_{i=1}^{n} y_i e_i $$
On a :
$$ \langle x, y \rangle = \sum_{i=1}^{n} \sum_{j=1}^{n} x_i y_j \langle e_i, e_j \rangle $$
Si la base est orthonormée, on a :
$$ \langle x, y \rangle = \sum_{i=1}^{n} x_i y_i $$

Autrement dit en notation matricielle, si $X = (x_1, \ldots, x_n)^T$ et $Y = (y_1, \ldots, y_n)^T$, on a :
$$ \langle x, y \rangle = X^T G Y $$
où $G$ est la matrice de Gram de la base $(e_1, \ldots, e_n)$, c'est-à-dire $G = (\langle e_i, e_j \rangle)_{1 \le i, j \le n}$.

---

</details>

## 4. Endomorphismes auto-adjoints et propriétés

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Espaces vectoriels normés
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(E, \langle \cdot, \cdot \rangle)$ un espace préhilbertien et $u \in \mathcal{L}(E)$. On dit que $u$ est auto-adjoint si pour tous $x, y \in E$, on a :
$$ \langle u(x), y \rangle = \langle x, u(y) \rangle $$

De plus, on a les propriétés suivantes :

1. Si $F$ est un sous-espace vectoriel de $E$ stable par $u$, alors $F^{\perp}$ est également stable par $u$.
2. $\operatorname{Ker}(u) = \operatorname{Im}(u)^{\perp}$ et $\operatorname{Im}(u) = \operatorname{Ker}(u)^{\perp}$.
3. Soit $p$ un projecteur. $p$ est un projecteur orthogonal $\iff$ $p$ est auto-adjoint.

---

</details>

## 5. Distance à un sous-espace vectoriel de dimension finie

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Espaces vectoriels normés
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(E, \langle \cdot, \cdot \rangle)$ un espace préhilbertien et $F$ un sous-espace vectoriel de dimension finie de $E$. Alors pour tout $x \in E$, on a :
$$ d(x, F) = \|x - P_F(x)\| $$
où $P_F(x)$ est le projeté orthogonal de $x$ sur $F$.

De plus, on a l'égalité :
$$\|x\|^2 = \|P_F(x)\|^2 + \|x - P_F(x)\|^2$$

---

</details>

## 6. Théorème de projection orthogonale

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Espaces vectoriels normés
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(E, \langle \cdot, \cdot \rangle)$ un espace préhilbertien et $F$ un sous-espace vectoriel de dimension finie de $E$. Alors pour tout $x \in E$, il existe un unique couple $(y, z) \in F \times F^{\perp}$ tel que :
$$ x = y + z $$
Autrement dit, $E = F \oplus F^{\perp}$.
De plus, $F^{\perp^{\perp}} = F$.

Si de plus $E$ est de dimension finie, on a :
$$ \dim E = \dim F + \dim F^{\perp} $$

---

</details>

## 7. Produit scalaire

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Espaces vectoriels normés
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Un produit scalaire sur un espace vectoriel $E$ sur le corps $\mathbb{K}$ est une forme bilinéaire (ou sesquilinéraire si $\mathbb{K} = \mathbb{C}$) qui associe à chaque paire de vecteurs $(x, y) \in E \times E$ un scalaire $\langle x, y \rangle \in \mathbb{K}$, et qui satisfait les propriétés suivantes :

1. **Bilinéaire/Sesquilinéaire** : $\langle \alpha x + y, z \rangle = \alpha \langle x, z \rangle + \langle y, z \rangle$ et $\langle x, \alpha y + z \rangle = \overline{\alpha} \langle x, y \rangle + \langle x, z \rangle$ pour tous $x, y, z \in E$ et $\alpha \in \mathbb{K}$.
2. **Symétrique** : $\langle x, y \rangle = \overline{\langle y, x \rangle}$ pour tous $x, y \in E$.
3. **Définie** : $\langle x, x \rangle = 0$ si et seulement si $x = 0$.
4. **Positive** : $\langle x, x \rangle \geq 0$.

---

</details>

## 8. Adjoint d'un endomorphisme

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Espaces vectoriels normés
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(E, \langle \cdot, \cdot \rangle)$ un espace préhilbertien et $u \in \mathcal{L}(E)$. Il existe un unique endomorphisme $u^* \in \mathcal{L}(E)$ tel que pour tous $x, y \in E$, on ait :
$$ \langle u(x), y \rangle = \langle x, u^*(y) \rangle $$
On dit que $u^*$ est l'adjoint de $u$.

De plus, si A est la matrice de $u$ dans une base orthonormée, alors la matrice de $u^*$ dans cette même base est $A^T$.

1. $u$ est symétrique $\iff$ $u = u^*$.
2. $u$ est anti-symétrique $\iff$ $u = -u^*$.
3. $u$ est un projecteur orthogonal $\iff$ $u = u^*$ et $u^2 = u$.
4. $u$ est une isométrie vectorielle (automorphisme orthogonal) $\iff$ $u^* u = \operatorname{Id}_E$.

On a les propriétés suivantes :
1. $u \mapsto u^*$ est linéaire involutive.
2. $(u \circ v)^* = v^* \circ u^*$.
3. $\operatorname{Ker}(u^*) = \operatorname{Im}(u)^{\perp}$ et $\operatorname{Im}(u^*) = \operatorname{Ker}(u)^{\perp}$.
4. Si $u$ est inversible, alors $u^*$ est inversible et $(u^{-1})^* = (u^*)^{-1}$.
5. Si un sous-espace vectoriel $F$ de $E$ est stable par $u$, alors $F^{\perp}$ est stable par $u^*$.

---

</details>

## 9. Matrice de passage

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Algèbre linéaire
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $E$ un $\mathbb{K}$-espace vectoriel de dimension finie et soient $B = (e_1, e_2, \ldots, e_n)$ et $B' = (e'_1, e'_2, \ldots, e'_n)$ deux bases de $E$.

La matrice de passage de la base $B$ à la base $B'$ est la matrice $P_{B \to B'} := P_{B', B} := \operatorname{Mat}_{B',B}(\operatorname{id_E})$<br>
Cette matrice est l'écriture en colonnes des vecteurs de la base $B$ dans la base $B'$ :

$$P_{B \to B'} = \begin{pmatrix} [e_1]_{B'} & [e_2]_{B'} & \cdots & [e_n]_{B'} \end{pmatrix}$$

De plus, $P_{B', B}^{-1} = P_{B, B'}$.


---

</details>

## 10. Mise en dualité

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Espaces vectoriels normés
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(E, \langle \cdot, \cdot \rangle)$ un espace préhilbertien. On définit l'application linéaire $f : E \to E^*$ par :
$$ f(x) = \langle x, \cdot \rangle $$
f est injective. Si $E$ est de dimension finie, $f$ est un isomorphisme.

---

</details>

## 11. Endomorphismes anti-symétriques et matrices anti-symétriques

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Espaces vectoriels normés
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---


Soit $(E, \langle \cdot, \cdot \rangle)$ un espace préhilbertien et $u \in \mathcal{L}(E)$. On dit que $u$ est anti-symétrique si pour tous $x, y \in E$, on a :
$$ \langle u(x), y \rangle = -\langle x, u(y) \rangle $$

Ceci équivaut à :
$$ \forall x \in E, \langle u(x), x \rangle = 0 $$

L'ensemble des endomorphismes anti-symétriques est noté $\mathcal{A}(E)$.
L'ensemble des matrices anti-symétriques est noté $\mathcal{A}_n(\mathbb{R})$.

On a les sommes directes suivantes :
$$ \mathcal{L}(E) = \mathcal{S}(E) \oplus \mathcal{A}(E) $$
$$\mathcal{M}_n(\mathbb{R}) = \mathcal{S}_n(\mathbb{R}) \oplus \mathcal{A}_n(\mathbb{R}) $$

---

</details>

## 12. Théorème spectral pour les endomorphismes symétriques

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Espaces vectoriels normés
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(E, \langle \cdot, \cdot \rangle)$ un espace euclidien et $u \in \mathcal{L}(E)$ un endomorphisme symétrique.

Alors toutes les valeurs propres de $u$ sont réelles, et il existe une base orthonormée de $E$ formée de vecteurs propres de $u$.

Application : Soit $A \in \mathcal{S}^+_n(\mathbb{R})$. Alors il existe une unique matrice $B \in \mathcal{S}^+_n(\mathbb{R})$ telle que $A = B^2$. On note $B = \sqrt{A}$.

---

</details>

## 13. Inégalités de Minkowski

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Espaces vectoriels normés
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(E, \langle \cdot, \cdot \rangle)$ un espace préhilbertien. Pour tous $x, y \in E$ :
$$ \|x+y\| \le \|x\| + \|y\| $$
Avec égalité si et seulement si $x$ et $y$ sont colinéaires de même sens (positivement liés).

---

</details>

## 14. Matrices équivalentes et caractérisation du rang

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Algèbre linéaire
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Deux matrices $A$ et $B \in \mathcal{M}_{n,p}(\mathbb{K})$ sont dites équivalentes si et seulement s'il existe deux matrices inversibles $P \in \operatorname{GL}_n(\mathbb{K})$ et $Q \in \operatorname{GL}_p(\mathbb{K})$ telles que $B = PAQ$.

Autrement dit, deux matrices sont équivalentes si elles représentent la même application linéaire dans des bases différentes.

Caractérisation du rang : Les matrices $A \in \mathcal{M}_{n,p}(\mathbb{K})$ de rang r sont exactement les matrices équivalentes à la matrice suivante :

$$
J_r =
\begin{pmatrix}
I_r & 0_{r,p-r} \\
0_{n-r,r} & 0_{n-r,p-r}
\end{pmatrix}
$$

---

</details>

## 15. Inégalité de Bessel

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Espaces vectoriels normés
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(E, \langle \cdot, \cdot \rangle)$ un espace préhilbertien et $(e_i)_{i \in \mathbb{N}}$ une famille orthonormée de $E$. Alors pour tout $x \in E$, la série $\sum |\langle x, e_i \rangle|^2$ converge et on a :
$$\sum_{i=0}^{\infty} |\langle x, e_i \rangle|^2 \le \|x\|^2$$

Une telle famille orthonormale est dite totale ssi $\overline{\operatorname{Vect}(e_i)_{i \in \mathbb{N}}} = E$.

La famille $(e_i)_{i \in \mathbb{N}}$ est totale ssi pour tout $x \in E$, on a l'égalité :
$$\sum_{i=0}^{\infty} |\langle x, e_i \rangle|^2 = \|x\|^2$$

<details>
<summary>Idée de preuve</summary>

---

Le membre de gauche est la limite de la norme au carré du projeté orthogonal de $x$ sur $\operatorname{Vect}(e_1, \ldots, e_n)$.

</details>

---

</details>

## 16. Orthogonal

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Algèbre linéaire
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $E$ un $\mathbb{K}$-espace vectoriel de dimension finie et soit $F \subset E$. On définit l'orthogonal de $F$ dans le dual $E^*$ par :
$$F^\perp = \{ f \in E^* \mid f(x) = 0, \forall x \in F \}$$
Soit $G \subset E^*$, on définit l'orthogonal de $G$ dans $E$ par :
$$G^\circ = \{ x \in E \mid f(x) = 0, \forall f \in G \}$$

---

</details>

## 17. Formules de polarisation

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Espaces vectoriels normés
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Soit $(E, \langle \cdot, \cdot \rangle)$ un espace préhilbertien réel. Pour tous $x, y \in E$ :
$$ \langle x, y \rangle = \frac{1}{2} (\|x+y\|^2 - \|x\|^2 - \|y\|^2) $$
$$ \langle x, y \rangle = \frac{1}{2} (\|x\|^2 + \|y\|^2 - \|x-y\|^2) $$
$$ \langle x, y \rangle = \frac{1}{4} (\|x+y\|^2 - \|x-y\|^2) $$

---

</details>

## 18. Espace euclidien

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Espaces vectoriels normés
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Un espace euclidien est un espace préhilbertien de dimension finie.

Rappel : un espace préhilbertien est un espace vectoriel sur $\mathbb{R}$ muni d'un produit scalaire. Il est noté $(E, \langle \cdot, \cdot \rangle)$.

---

</details>

## 19. Espace préhilbertien

<details>
<summary><b>Chapitre</b></summary>
<blockquote>
Espaces vectoriels normés
</blockquote>
</details>

<details>
<summary><b>Énoncé</b></summary>

---

Un espace préhilbertien est un espace vectoriel sur $\mathbb{R}$ muni d'un produit scalaire. Il est noté $(E, \langle \cdot, \cdot \rangle)$.

---

</details>

