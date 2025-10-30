# 📚 Todas as Funções Matemáticas em PHP (Relativas a Aritmética e Matemática)

### 🔵 Funções Aritméticas Básicas:

|Função|Descrição|
|:--|:--|
|`abs($numero)`|Valor absoluto|
|`ceil($numero)`|Arredonda para cima|
|`floor($numero)`|Arredonda para baixo|
|`round($numero, $precisao = 0, $modo = PHP_ROUND_HALF_UP)`|Arredonda para o inteiro mais próximo|
|`intdiv($dividendo, $divisor)`|Divisão inteira (resultado sem decimal)|
|`fmod($x, $y)`|Resto de divisão de números reais (floats)|
|`pow($base, $expoente)`|Potência|
|`sqrt($numero)`|Raiz quadrada|

---

### 🔵 Funções de Números Aleatórios:

|Função|Descrição|
|:--|:--|
|`rand()`|Número aleatório|
|`rand($min, $max)`|Número aleatório entre mínimo e máximo|
|`mt_rand()`|Número aleatório usando Mersenne Twister (mais rápido que rand)|
|`random_int($min, $max)`|Número aleatório criptograficamente seguro|

---

### 🔵 Funções de Valor Mínimo/Máximo:

|Função|Descrição|
|:--|:--|
|`min($valor1, $valor2, ...)`|Retorna o menor valor|
|`max($valor1, $valor2, ...)`|Retorna o maior valor|

---

### 🔵 Funções de Operações Avançadas:

|Função|Descrição|
|:--|:--|
|`hypot($x, $y)`|Calcula a hipotenusa (√(x² + y²))|
|`deg2rad($graus)`|Converte graus para radianos|
|`rad2deg($radianos)`|Converte radianos para graus|

---

### 🔵 Funções Trigonométricas:

|Função|Descrição|
|:--|:--|
|`sin($angulo)`|Seno|
|`cos($angulo)`|Cosseno|
|`tan($angulo)`|Tangente|
|`asin($valor)`|Arco seno (resultado em radianos)|
|`acos($valor)`|Arco cosseno|
|`atan($valor)`|Arco tangente|
|`atan2($y, $x)`|Arco tangente das coordenadas x e y (ângulo correto no plano)|

---

### 🔵 Funções Exponenciais e Logarítmicas:

|Função|Descrição|
|:--|:--|
|`exp($valor)`|Retorna e elevado à potência informada|
|`expm1($valor)`|Retorna exp($valor) - 1 com maior precisão|
|`log($numero, $base = M_E)`|Logaritmo do número (base pode ser natural ou personalizada)|
|`log10($numero)`|Logaritmo na base 10|
|`log1p($numero)`|Logaritmo de (1 + número) com alta precisão|

---

### 🔵 Funções de Arredondamento Específico:

|Função|Descrição|
|:--|:--|
|`round($valor, $precisao = 0, $modo = PHP_ROUND_HALF_UP)`|Arredonda com modos específicos (pra cima, pra baixo, empates, etc.)|

Modos possíveis do `round()`:

- `PHP_ROUND_HALF_UP` (padrão) → Arredonda para cima se for 0.5
    
- `PHP_ROUND_HALF_DOWN` → Arredonda para baixo se for 0.5
    
- `PHP_ROUND_HALF_EVEN` → Arredonda para par
    
- `PHP_ROUND_HALF_ODD` → Arredonda para ímpar
    

---

### 🔵 Outras Funções Relacionadas:

|Função|Descrição|
|:--|:--|
|`bindec($binario)`|Converte de binário para decimal|
|`decbin($decimal)`|Converte de decimal para binário|
|`dechex($decimal)`|Converte de decimal para hexadecimal|
|`hexdec($hexadecimal)`|Converte de hexadecimal para decimal|
|`octdec($octal)`|Converte de octal para decimal|
|`base_convert($numero, $baseDe, $basePara)`|Converte número entre bases (ex: binário → decimal)|

# 📋 Exemplo Usando as Funções Matemáticas do PHP:

```php
<?php

// Valores base
$a = -9.5;
$b = 4;
$c = 2.5;

// -----------------------
// Operações Aritméticas Simples
echo "abs(-9.5) = " . abs($a) . "<br>";      // Valor absoluto
echo "ceil(2.5) = " . ceil($c) . "<br>";      // Arredonda para cima
echo "floor(2.5) = " . floor($c) . "<br>";    // Arredonda para baixo
echo "round(2.5) = " . round($c) . "<br>";    // Arredonda normal
echo "intdiv(9, 4) = " . intdiv(9, 4) . "<br>"; // Divisão inteira
echo "fmod(9.5, 4) = " . fmod(9.5, 4) . "<br>"; // Resto de divisão real
echo "pow(2, 3) = " . pow(2, 3) . "<br>";      // Potência
echo "sqrt(9) = " . sqrt(9) . "<br>";          // Raiz quadrada

echo "<hr>";

// -----------------------
// Números Aleatórios
echo "rand(1, 100) = " . rand(1, 100) . "<br>";
echo "mt_rand(1, 100) = " . mt_rand(1, 100) . "<br>";
echo "random_int(1, 100) = " . random_int(1, 100) . "<br>";

echo "<hr>";

// -----------------------
// Comparação
echo "min(5, 9, -1, 4) = " . min(5, 9, -1, 4) . "<br>";
echo "max(5, 9, -1, 4) = " . max(5, 9, -1, 4) . "<br>";

echo "<hr>";

// -----------------------
// Trigonometria
echo "sin(PI/2) = " . sin(M_PI/2) . "<br>";     // Seno de 90°
echo "cos(0) = " . cos(0) . "<br>";             // Cosseno de 0°
echo "tan(M_PI/4) = " . tan(M_PI/4) . "<br>";   // Tangente de 45°
echo "asin(1) = " . asin(1) . " rad<br>";       // Arco seno
echo "acos(0) = " . acos(0) . " rad<br>";       // Arco cosseno
echo "atan(1) = " . atan(1) . " rad<br>";       // Arco tangente
echo "atan2(1, 1) = " . atan2(1, 1) . " rad<br>"; // Arco tangente de y/x

echo "<hr>";

// -----------------------
// Exponencial e Logaritmo
echo "exp(1) = " . exp(1) . "<br>";               // e^1
echo "expm1(1) = " . expm1(1) . "<br>";            // e^1 - 1
echo "log(10) = " . log(10) . "<br>";              // log natural (base e)
echo "log10(1000) = " . log10(1000) . "<br>";      // log base 10
echo "log1p(1) = " . log1p(1) . "<br>";            // log(1+valor)

echo "<hr>";

// -----------------------
// Conversão de Ângulos
echo "deg2rad(180) = " . deg2rad(180) . " rad<br>"; // 180 graus em radianos
echo "rad2deg(M_PI) = " . rad2deg(M_PI) . " graus<br>"; // PI radianos em graus

echo "<hr>";

// -----------------------
// Outras conversões de base
echo "bindec('1010') = " . bindec('1010') . "<br>"; // binário para decimal
echo "decbin(10) = " . decbin(10) . "<br>";         // decimal para binário
echo "dechex(255) = " . dechex(255) . "<br>";       // decimal para hexadecimal
echo "hexdec('ff') = " . hexdec('ff') . "<br>";     // hexadecimal para decimal
echo "octdec('12') = " . octdec('12') . "<br>";     // octal para decimal
echo "base_convert('1010', 2, 10) = " . base_convert('1010', 2, 10) . "<br>"; // binário para decimal usando base_convert

echo "<hr>";

// -----------------------
// Hipotenusa
echo "hypot(3, 4) = " . hypot(3, 4) . "<br>"; // √(3² + 4²) = 5

?>
```
