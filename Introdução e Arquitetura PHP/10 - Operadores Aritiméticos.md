# 🔢 **Operadores Aritméticos em [[PHP]]**

Em PHP, os **operadores aritméticos** permitem executar cálculos matemáticos com inteiros, floats e até strings numéricas. A linguagem oferece suporte completo a operações básicas, exponenciação e operadores compostos.

---

## ⚙️ **1. Operadores Aritméticos Básicos**

|Operador|Descrição|Exemplo|Resultado|
|---|---|---|---|
|`+`|Adição|`5 + 2`|`7`|
|`-`|Subtração|`5 - 2`|`3`|
|`*`|Multiplicação|`5 * 2`|`10`|
|`/`|Divisão|`5 / 2`|`2.5`|
|`%`|Módulo (resto da divisão)|`5 % 2`|`1`|

### Exemplo:

```php
$a = 5;
$b = 2;

echo "Soma: " . ($a + $b) . PHP_EOL;
echo "Subtração: " . ($a - $b) . PHP_EOL;
echo "Multiplicação: " . ($a * $b) . PHP_EOL;
echo "Divisão: " . ($a / $b) . PHP_EOL;
echo "Módulo: " . ($a % $b) . PHP_EOL;
```

> 🔎 A divisão **sempre retorna float**, mesmo entre inteiros.

---

## ⚡ **2. Exponenciação (Potência)**

Desde o PHP 5.6, temos o operador `**`:

```php
echo 5 ** 2; // 25
echo 2 ** 3 ** 2; // 512 (pois é associativo à direita: 2 ** (3 ** 2))
```

> 📌 Antes do PHP 5.6, usava-se `pow(5, 2)`.

---

## 📊 **3. Precedência dos Operadores**

A ordem de execução padrão segue:

1. **Parênteses `()`**
2. **Exponenciação `**`**
3. **Multiplicação `*`, Divisão `/`, Módulo `%`**
4. **Adição `+`, Subtração `-`**

### Exemplo:

```php
$resultado = 3 + 4 * 5; // Multiplica antes: 3 + (4*5) = 23
echo $resultado;
```

### Mudando a ordem:

```php
$resultado = (3 + 4) * 5; // 7 * 5 = 35
echo $resultado;
```

---

## 🧮 **4. Operadores de Atribuição Aritmética**

Operadores que **atualizam o valor da própria variável**:

|Operador|Equivalente|Exemplo|Resultado|
|---|---|---|---|
|`+=`|`$a = $a + b`|`$a += 2`|Soma|
|`-=`|`$a = $a - b`|`$a -= 2`|Subtrai|
|`*=`|`$a = $a * b`|`$a *= 2`|Multiplica|
|`/=`|`$a = $a / b`|`$a /= 2`|Divide|
|`%=`|`$a = $a % b`|`$a %= 2`|Módulo|
|`**=`|`$a = $a ** b`|`$a **= 3`|Potência|

### Exemplo:

```php
$a = 10;
$a += 5;
echo $a; // 15

$a **= 2;
echo $a; // 225
```

---

## 🔁 **5. Incremento e Decremento**

|Operador|Tipo|Descrição|
|---|---|---|
|`++$a`|Prefixado|Incrementa antes de usar|
|`$a++`|Pós|Usa, depois incrementa|
|`--$a`|Prefixado|Decrementa antes de usar|
|`$a--`|Pós|Usa, depois decrementa|

```php
$a = 5;
echo ++$a; // 6
echo $a++; // 6 (mas agora $a é 7)
```

---

## 🧠 **6. Detalhes e Boas Práticas**

- PHP **trunca automaticamente** strings numéricas em contextos aritméticos:
    
    ```php
    echo "10abc" + 5; // 15 (mas cuidado!)
    ```
    
- Sempre use **validação com `is_numeric()`** ou **`filter_var()`** ao receber dados externos.
    
- Para **alta precisão decimal** (financeiro, científico), use `bcmath`:
    
    ```php
    echo bcadd("1.1", "2.2", 2); // 3.30
    ```
    
- Em operações com floats, **arredondamentos errados são comuns**:
    
    ```php
    var_dump(0.1 + 0.2); // 0.30000000000000004
    ```
    

---

## ✅ Conclusão

|Recurso|Suporte|
|---|---|
|Operações básicas|✅|
|Exponenciação|✅ (`**` ou `pow()`)|
|Operadores compostos|✅|
|Ordem de precedência|✅|
|Casting automático|✅ (mas com cautela)|
|Incremento/decremento|✅|
|Alta precisão (BCMath)|✅|

PHP é poderoso e flexível em operações matemáticas, oferecendo desde o básico até cálculos com precisão controlada.