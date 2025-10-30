# 🧮 O que é **BCMath** no [[PHP]]?

**BCMath** (do inglês: **Binary Calculator Math**) é uma **extensão nativa do PHP** usada para realizar **operações matemáticas com precisão arbitrária**, utilizando **strings em vez de números comuns (int ou float)**.

> 📌 **BCMath é ideal para operações financeiras, científicas ou qualquer cenário onde a precisão decimal absoluta é fundamental.**

---

## ❓ Por que usar BCMath?

### ✅ Problema com floats:

PHP (assim como a maioria das linguagens) representa **números de ponto flutuante** com base no padrão IEEE 754, o que pode gerar **erros de arredondamento**, como:

```php
echo 0.1 + 0.2; // Saída: 0.30000000000000004
```

Isso **não é aceitável em sistemas financeiros**, onde centavos e arredondamentos são críticos.

### ✅ Solução com BCMath:

Com BCMath, você trabalha com **strings numéricas** e define explicitamente a **precisão decimal**:

```php
echo bcadd("0.1", "0.2", 2); // Saída: 0.30
```

---

## 🔧 Como usar BCMath

|Função|Descrição|
|---|---|
|`bcadd()`|Soma com precisão definida|
|`bcsub()`|Subtração|
|`bcmul()`|Multiplicação|
|`bcdiv()`|Divisão|
|`bcmod()`|Módulo (resto)|
|`bcpow()`|Potência|
|`bcsqrt()`|Raiz quadrada|
|`bcscale()`|Define precisão padrão global|
|`bccomp()`|Compara dois números|

---

## 📌 Exemplos práticos

### 🔹 Soma com precisão

```php
echo bcadd("1.234", "5.678", 3); // 6.912
```

### 🔹 Multiplicação com casas fixas

```php
echo bcmul("2.5", "4", 2); // 10.00
```

### 🔹 Comparação (retorna -1, 0 ou 1)

```php
echo bccomp("1.5", "1.500", 3); // 0 (são iguais com 3 casas)
```

---

## 🧠 Características Técnicas

- **Usa strings** como entrada e saída
- **Evita perdas de precisão** de ponto flutuante
- Aceita **precisão arbitrária** (você escolhe quantas casas decimais usar)
- Não é adequada para grandes volumes de cálculos complexos — foca em **precisão, não performance**

---

## ✅ Preciso ativar algo?

- A extensão **BCMath** já vem **ativa por padrão** na maioria das distribuições do PHP (inclusive XAMPP, Laragon, Docker, etc).
- Para checar se está disponível:

```php
var_dump(function_exists('bcadd')); // true
```

Se retornar `false`, você deve habilitar a extensão no `php.ini`:

```ini
extension=bcmath
```

---

## 🔐 Casos de uso comuns

|Cenário|Por que usar BCMath?|
|---|---|
|Sistema de pagamento|Evita erro com casas decimais|
|Impostos, descontos|Precisão matemática e controle total|
|Criptografia ou hashing|Alguns algoritmos usam aritmética de precisão|
|Conversões financeiras|Entre moedas com múltiplas casas decimais|
|Cálculos científicos|Quando precisão é mais importante que performance|

---

## ✅ Conclusão

**BCMath** é a solução mais confiável no PHP para cálculos precisos com decimais, especialmente:

- Cálculos de valores monetários
- Prevenção de erros com `float`
- Controle absoluto sobre a precisão

> Se você trabalha com finanças, impostos, ou precisa garantir exatidão matemática, **BCMath é indispensável**.