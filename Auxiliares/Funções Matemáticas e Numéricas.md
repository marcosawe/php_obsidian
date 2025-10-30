# 🔢 **Todas as Funções Matemáticas e Numéricas em PHP**

> 📌 Documentação oficial: [https://www.php.net/manual/en/ref.math.php](https://www.php.net/manual/en/ref.math.php)

---

## 🧮 1. **Operações Aritméticas e Básicas**

|Função|Descrição|
|---|---|
|`abs($valor)`|Retorna o valor absoluto|
|`round($valor, casas)`|Arredonda o número|
|`ceil($valor)`|Arredonda **para cima**|
|`floor($valor)`|Arredonda **para baixo**|
|`intdiv($a, $b)`|Divisão inteira (descarta decimais)|
|`fmod($a, $b)`|Resto da divisão em ponto flutuante|
|`$a % $b`|Resto da divisão inteira|

---

## 📐 2. **Potência, Raiz e Logaritmos**

|Função|Descrição|
|---|---|
|`pow($base, $expoente)`|Exponenciação (`base^expoente`)|
|`$x ** $y`|Operador de potência (desde PHP 5.6+)|
|`sqrt($valor)`|Raiz quadrada|
|`exp($x)`|`e` elevado à potência de `$x`|
|`log($x, $base)`|Logaritmo de `$x` na base desejada|
|`log10($x)`|Logaritmo decimal|
|`log1p($x)`|Logaritmo de (1 + x), mais preciso para x → 0|

---

## 🧪 3. **Trigonometria**

|Função|Descrição|
|---|---|
|`sin($x)`|Seno|
|`cos($x)`|Cosseno|
|`tan($x)`|Tangente|
|`asin($x)`|Arco seno|
|`acos($x)`|Arco cosseno|
|`atan($x)`|Arco tangente|
|`atan2($y, $x)`|Arco tangente de dois argumentos|
|`deg2rad($graus)`|Converte graus para radianos|
|`rad2deg($radianos)`|Converte radianos para graus|
|`hypot($x, $y)`|Hipotenusa (√(x² + y²))|

---

## 🧮 4. **Mínimo, Máximo e Aleatórios**

|Função|Descrição|
|---|---|
|`min(...$valores)`|Retorna o menor valor|
|`max(...$valores)`|Retorna o maior valor|
|`rand($min, $max)`|Número aleatório entre min e max|
|`mt_rand($min, $max)`|Versão mais rápida e segura de `rand()`|
|`lcg_value()`|Float pseudo-aleatório entre 0.0 e 1.0|
|`mt_getrandmax()`|Máximo valor gerado por `mt_rand()`|
|`getrandmax()`|Máximo valor gerado por `rand()`|
|`srand()` / `mt_srand()`|Define a semente do gerador aleatório|

---

## 📏 5. **Precisão e Constantes Numéricas**

|Constante ou Função|Descrição|
|---|---|
|`pi()`|Retorna o valor de π (pi ≈ 3.14159...)|
|`M_PI`|Constante de π (π)|
|`M_E`|Constante de Euler (≈ 2.71828)|
|`M_LN2`, `M_LN10`|Logaritmos naturais de 2 e 10|
|`M_LOG2E`, `M_LOG10E`|Logaritmos base 2 e 10 de Euler|
|`M_SQRT2`, `M_SQRT1_2`|Raiz de 2 e 1/2|
|`is_nan($x)`|Verifica se o valor é NaN (Not a Number)|
|`is_infinite($x)`|Verifica se é infinito|
|`is_finite($x)`|Verifica se é finito|

---

## 🧰 6. **[[BCMath]] — Matemática de Alta Precisão (com string)**

|Função|Descrição|
|---|---|
|`bcadd($a, $b, $prec)`|Soma com precisão|
|`bcsub($a, $b, $prec)`|Subtração com precisão|
|`bcmul($a, $b, $prec)`|Multiplicação com precisão|
|`bcdiv($a, $b, $prec)`|Divisão com precisão|
|`bcmod($a, $b)`|Módulo (resto) com precisão|
|`bcpow($a, $b, $prec)`|Potência com precisão|
|`bcsqrt($a, $prec)`|Raiz quadrada com precisão|
|`bcscale($prec)`|Define precisão padrão global|
|`bccomp($a, $b, $prec)`|Compara dois números|

> ℹ️ Retornam **string**. Ideal para sistemas bancários, fiscais ou contábeis.

---

## 🧠 7. **Outras Funções Úteis**

|Função|Descrição|
|---|---|
|`bindec($bin)`|Converte binário para decimal|
|`decbin($dec)`|Converte decimal para binário|
|`dechex($dec)`|Converte decimal para hexadecimal|
|`hexdec($hex)`|Converte hexadecimal para decimal|
|`octdec($octal)`|Converte octal para decimal|
|`base_convert($valor, base_de, base_para)`|Converte entre bases|

---

## ✅ Conclusão

PHP fornece um **conjunto poderoso e completo de funções matemáticas e numéricas**, com suporte para:

- Aritmética básica e científica
- Alta precisão decimal (BCMath)
- Trigonometria e logaritmos
- Conversão entre bases numéricas
- Aleatoriedade e geração de dados

[[Funções Matemáticas Aritiméticas]]