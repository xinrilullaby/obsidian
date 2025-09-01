Варіант 20
**#1**
Довести тотожність множин
$(A\cup B)\backslash{}C=(A\backslash{}C)\cup(B\backslash{}C)$
$(A\cup B)\backslash{}C=(A\cup B)\cap \overline{C}=(A\cap \overline{C})\cup(B\cap \overline{C})=(A\backslash{}C)\cup(B\backslash{}C)$
**#2**
Встановити взаємовідносини множин:
$X=(A\backslash{}B)\cap C;Y=(A\cap C)\backslash{}(B\cap C)$
$X=(A\backslash{}B)\cap C=(A\cap \overline{B})\cap C=A\cap C\cap \overline{B}$
$Y=(A\cap C)\backslash{}(B\cap C)=(A\cap C)\cap(\overline{B\cap C})=(A\cap C)\cap(\overline{B}\cup \overline{C})=((A\cap B)\cap \overline{B})\cup((A\cap B)\cap \overline{C})$
$(A\cap \overline{B})\cap C\subset((A\cap B)\cap \overline{B})\cup((A\cap B)\cap \overline{C})$
$X\subset Y$
**#3**
Довести, що твердження правильне $\forall a>0$ методом математичної індукції:
$1\cdot 2^2+2\cdot3^2+...+(n-1)n^2=\frac{n(n^2-1)(3n+2)}{12}$
Нехай $n=k, k>0$:
$1\cdot 2^2+2\cdot3^2+...+(k-1)k^2=\frac{k(k^2-1)(3k+2)}{12}$
припустимо що твердження правильне за $n=k+1, k>0$
$1\cdot2^2\cdot 3^2+...+(k-1)k^2+((k+1)-1)(k+1)^2=\frac{(k+1)((k+1)^2-1)(3(k+1)+2)}{12}$
$\frac{k(k^2-1)(3k+2)}{12}+((k+1)-1)(k+1)^2=\frac{(k+1)((k+1)^2-1)(3(k+1)+2)}{12}$
$\frac{k(k^2-1)(3k+2)+12((k+1)-1)(k+1)^2}{12}=\frac{(k+1)((k+1)^2-1)(3(k+1)+2)}{12}$

$k(k^2-1)(3k+2)+12((k+1)-1)(k+1)^2=(k+1)((k+1)^2-1)(3(k+1)+2)$
$k(k^2-1)(3k+2)+12k(k+1)^2=(k+1)((k+1)^2-1)(3k+5)$
$k(k^2-1)(3k+2)+12k(k+1)^2=(k+1)(k^2+2k+1-1)(3k+5)$
$k(k-1)(k+1)(3k+2)+12k(k+1)^2=(k+1)(k^2+2k+1-1)(3k+5)$
$k(k-1)(k+1)(3k+2)+12k(k+1)^2=(k+1)(k^2+2k)(3k+5)$
$k(k-1)(3k+2)+12k(k+1)=(k^2+2k)(3k+5)$
$k(k-1)(3k+2)+12k(k+1)=k(k+2)(3k+5)$
$(k-1)(3k+2)+12(k+1)=(k+2)(3k+5)$
$3k^2+2k-3k-2+12k+12=3k^2+5k+6k+10$
$3k^2-k-2+12k+12=3k^2+5k+6k+10$
$3k^2+11k+10=3k^2+11k+10$

Обидві сторони рівні, що означає що твердження правильне і за $\forall k+1, k>0$












