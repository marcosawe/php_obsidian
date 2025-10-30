# 📝 **Operadores de Atribuição em [[PHP]]**

Em PHP, os **operadores de atribuição** permitem **atualizar o valor de uma variável com base em seu valor atual**, sem precisar reescrever a operação inteira. Isso torna o código mais limpo, direto e performático.

---

## 🔹 1. Operadores de Atribuição Básicos

|Operador|Exemplo|Equivalente a|Descrição|
|---|---|---|---|
|`=`|`$x = 1`|`$x = 1`|Atribui um valor|
|`+=`|`$x += 1`|`$x = $x + 1`|Soma e atribui|
|`-=`|`$x -= 1`|`$x = $x - 1`|Subtrai e atribui|
|`*=`|`$x *= 2`|`$x = $x * 2`|Multiplica e atribui|
|`/=`|`$x /= 2`|`$x = $x / 2`|Divide e atribui|
|`%=`|`$x %= 2`|`$x = $x % 2`|Módulo e atribui|
|`**=`|`$x **= 3`|`$x = $x ** 3`|Exponenciação e atribuição|

### Exemplo:

```php
$x = 10;
$x += 5;  // $x agora é 15
$x *= 2;  // $x agora é 30
echo $x;
```

---

## 🔸 2. Operadores de Atribuição com Strings

Em PHP, você pode usar `.=` para **concatenar strings** de forma eficiente:

|Operador|Exemplo|Equivalente a|
|---|---|---|
|`.=`|`$s .= "abc"`|`$s = $s . "abc"`|

### Exemplo:

```php
$mensagem = "Olá";
$mensagem .= ", mundo!";
echo $mensagem; // "Olá, mundo!"
```

---

## ⚙️ 3. Operadores de Atribuição Bit a Bit

Esses operadores são usados para manipular diretamente os bits de um número inteiro.

|Operador|Exemplo|Equivalente a|Descrição|
|---|---|---|---|
|`&=`|`$x &= $y`|`$x = $x & $y`|AND bit a bit|
|`|=`|`$x|= $y`|
|`^=`|`$x ^= $y`|`$x = $x ^ $y`|XOR bit a bit|
|`<<=`|`$x <<= 2`|`$x = $x << 2`|Deslocamento para a esquerda|
|`>>=`|`$x >>= 1`|`$x = $x >> 1`|Deslocamento para a direita|

### Exemplo prático:

```php
$valor = 5;      // 0101 em binário
$valor <<= 1;    // 1010 (multiplica por 2)
echo $valor;     // 10
```

---

## 💡 4. Tipos de Dados Suportados

|Tipo de Dado|Operadores válidos|
|---|---|
|**Inteiros**|Todos os aritméticos e bit a bit|
|**Floats**|Aritméticos (`+=`, `*=`, etc.)|
|**Strings**|Apenas `.=`|
|**Arrays**|Somente `=` (atribuição direta)|

> ⚠️ Não há operadores compostos para arrays. Use funções (`array_merge`, `array_map`, etc.) para combinar.

---

## 🧠 5. Considerações e Boas Práticas

- Todos os operadores compostos **modificam o valor original da variável**.
- São ideais para **loops, contadores e cálculos acumulativos**.
- A concatenação com `.=` é **mais performática** que usar `.` repetidamente.
- Em cálculos com floats, cuidado com **precisão decimal**.

---

## ✅ Exemplo Consolidado

```php
$a = 10;
$a += 5;       // 15
$a *= 2;       // 30
$a -= 10;      // 20
$a /= 4;       // 5
$a %= 3;       // 2
$a **= 3;      // 8

$msg = "PHP";
$msg .= " é incrível!"; // Concatenando

$flags = 0b0101;
$flags |= 0b0010; // Ativa um novo bit

echo "Resultado: $a\n";
echo "Mensagem: $msg\n";
echo "Flags: $flags\n";
```

---

## ✅ Conclusão

PHP oferece **operadores de atribuição simples e poderosos** para:

- Otimizar escrita de código
- Reduzir repetições
- Manipular números, strings e bits com clareza e controle

Esses operadores fazem parte das ferramentas fundamentais para quem quer escrever **código PHP limpo, rápido e expressivo**.