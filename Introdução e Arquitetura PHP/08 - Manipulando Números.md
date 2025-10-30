# 🔢 Guia Completo: Manipulação de Números em [[PHP]]

---

## 🧱 1. Declaração de Números

PHP possui dois principais tipos numéricos primitivos:

|Tipo|Exemplo|Observações|
|---|---|---|
|**int**|`100`, `-5`|Inteiros de 32 ou 64 bits, conforme o sistema|
|**float**|`3.14`, `-0.1`|Números de ponto flutuante com dupla precisão|

### Exemplos:

```php
$idade = 30;              // int
$altura = 1.75;           // float
$grande = 1_000_000;      // Separador visual (PHP 7.4+)
```

> ⚠️ PHP é fracamente tipado: variáveis podem mudar de tipo conforme o contexto.

---

## 🔁 2. Conversão entre Tipos Numéricos

```php
$valor = "150.75";
$comoFloat = (float) $valor; // 150.75
$comoInt = (int) $valor;     // 150 (trunca)
```

- `(int)` → força conversão para inteiro
- `(float)` ou `(double)` → converte para número decimal
- `intval()`, `floatval()` → versões em forma de função

---

## ➗ 3. Operações Aritméticas

```php
$a = 10;
$b = 3;

echo $a + $b; // 13
echo $a - $b; // 7
echo $a * $b; // 30
echo $a / $b; // 3.333...
echo $a % $b; // 1 (resto)
```

### Divisão Inteira com `intdiv()`

```php
echo intdiv(10, 3); // 3
```

> `intdiv()` retorna **apenas a parte inteira**, truncando o valor.

---

## 📦 4. Operações Avançadas com a Função `Math`

|Função|Descrição|
|---|---|
|`sqrt($x)`|Raiz quadrada|
|`pow($x, $y)`|Potência `x` elevado a `y`|
|`abs($x)`|Valor absoluto|
|`round($x, n)`|Arredonda com `n` casas|
|`ceil($x)`|Arredonda para cima|
|`floor($x)`|Arredonda para baixo|
|`min(...$valores)`|Retorna o menor|
|`max(...$valores)`|Retorna o maior|
|`rand(min, max)`|Número aleatório (int)|
|`mt_rand()`|Versão mais rápida de `rand()`|

### Exemplo:

```php
echo sqrt(144);       // 12
echo pow(2, 10);      // 1024
echo abs(-15);        // 15
echo round(3.1415, 2); // 3.14
```

---

## 🧮 5. Precisão com BCMath (Alta Precisão Decimal)

Para **operações com alta precisão**, como cálculos financeiros:

```php
echo bcadd("1.234", "5.678", 3); // 6.912
echo bcmul("3.5", "2", 2);       // 7.00
```

|Função|Descrição|
|---|---|
|`bcadd()`|Soma com precisão decimal|
|`bcsub()`|Subtração|
|`bcmul()`|Multiplicação|
|`bcdiv()`|Divisão|
|`bcmod()`|Módulo (resto)|
|`bcpow()`|Potência|

> 📌 Todas retornam string para preservar precisão.

---

## 🧬 6. Operações Bit a Bit

|Operador|Significado|Exemplo|Resultado|
|---|---|---|---|
|`&`|AND bit a bit|`5 & 3`|`1`|
|`|`|OR bit a bit|`5 \| 3`|
|`^`|XOR bit a bit|`5 ^ 3`|`6`|
|`~`|NOT bit a bit|`~5`|`-6`|
|`<<`|Shift à esquerda|`5 << 1`|`10`|
|`>>`|Shift à direita|`5 >> 1`|`2`|

```php
echo 5 & 3;  // 1
echo 5 | 3;  // 7
echo 5 ^ 3;  // 6
echo ~5;     // -6
```

---

## 🔍 7. Verificação de Tipo Numérico

|Função|Retorno|
|---|---|
|`is_int($x)`|true se for int|
|`is_float($x)`|true se for float|
|`is_numeric($x)`|true se for número ou string numérica|
|`gettype($x)`|Retorna o tipo (ex: "integer", "double")|

### Exemplo:

```php
$valor = "3.14";
if (is_numeric($valor)) {
    echo "É um número!";
}
```

---

## 💰 8. Formatação de Números

### `number_format()` – usado para moeda, dados legíveis, etc.

```php
$preco = 1299.99;

echo number_format($preco, 2, ',', '.'); // "1.299,99"
echo number_format(1234.5, 2);          // "1,234.50"
```

|Parâmetro|Descrição|
|---|---|
|1º|Número|
|2º|Casas decimais|
|3º (opcional)|Separador decimal|
|4º (opcional)|Separador de milhar|

---

## 🎲 9. Geração de Números Aleatórios

```php
echo rand(1, 100);      // Aleatório de 1 a 100
echo mt_rand(1, 100);   // Versão mais rápida
```

Para floats entre 0 e 1:

```php
echo lcg_value(); // 0.0 até 1.0
```

---

## ✅ Conclusão

Com os recursos nativos e extensão `bcmath`, o PHP oferece:

- **Flexibilidade com tipagem dinâmica**
- **Operações aritméticas, lógicas e de precisão**
- **Formatação numérica profissional**
- **Verificações e manipulações seguras**
- **Cálculo binário e financeiro em alto nível**

---

## 🧪 Exemplo Prático Consolidado

```php
<?php

$a = 100.75;
$b = (int) $a;               // 100
$soma = $a + 10;             // 110.75
$divisao = $a / 3;           // 33.58
$resto = $a % 3;             // 1.75
$raiz = sqrt(64);            // 8
$potencia = pow(2, 8);       // 256
$arredondado = round($a, 1); // 100.8

$preciso = bcadd("1.1", "2.2", 2); // 3.30

echo "Soma: $soma\n";
echo "Divisão: $divisao\n";
echo "Resto: $resto\n";
echo "Raiz: $raiz\n";
echo "Potência: $potencia\n";
echo "Arredondado: $arredondado\n";
echo "Alta precisão: $preciso\n";
```

---

# Todas as Funções matemáticas e Numéricas

[[Funções Matemáticas e Numéricas]]