# 🔄 **Casting e Conversão de Tipos em [[PHP]]**

Em PHP, **casting** é o processo de **converter um tipo de dado em outro**, como transformar uma string em número, um número em booleano, etc. PHP é **fracamente tipado**, o que significa que ele realiza muitas conversões automaticamente, mas também permite conversões **explícitas e seguras**.

---

## 🔹 1. Conversões Implícitas

PHP realiza conversões **automáticas** conforme o contexto:

```php
$numero = "10.5" + 5; // $numero vira float 15.5
$texto = "100";
$soma = $texto + 50; // 150 (string é convertida para int)
```

> ⚠️ Cuidado: conversões implícitas nem sempre são seguras para dados externos (ex: formulários).

---

## 🔸 2. Conversão Explícita (Casting)

Você pode forçar a conversão com **casting entre parênteses**:

```php
$valor = "123.45";

$comoInt = (int) $valor;     // 123 (truncado)
$comoFloat = (float) $valor; // 123.45
$comoBool = (bool) $valor;   // true
$comoString = (string) 150;  // "150"
```

---

## 📥 3. Conversão de String para Número

### Manual (por casting):

```php
$valor = "50.25";
$numero = (float) $valor;
```

### Funções úteis:

|Função|Retorno|
|---|---|
|`intval("42")`|42 (int)|
|`floatval("10.5")`|10.5 (float)|
|`is_numeric()`|Verifica se pode ser número|

### Exemplo com validação:

```php
$entrada = "abc";

if (is_numeric($entrada)) {
    $numero = (float) $entrada;
    echo "Número: $numero";
} else {
    echo "Valor inválido";
}
```

---

## 📤 4. Conversão de Número para String

### Automática:

```php
$numero = 25;
$texto = "Valor: " . $numero;
```

### Usando `strval()`:

```php
$numero = 10.5;
echo strval($numero); // "10.5"
```

---

## 🎯 5. Conversão com Formatação (`number_format`, `sprintf`, etc.)

```php
$valor = 1234.567;

echo number_format($valor, 2); // "1,234.57"
echo sprintf("Valor: %.2f", $valor); // "Valor: 1234.57"
```

### Interpolação formatada (PHP 8.2+ com `Stringable`) ou tradicional:

```php
$preco = 19.9;
echo "Preço: R$ " . number_format($preco, 2, ',', '.'); // "Preço: R$ 19,90"
```

---

## 🧰 6. Conversão de Booleanos

```php
$bool = (bool) 1; // true
$bool = (bool) 0; // false
$bool = (bool) ""; // false
$bool = (bool) "0"; // false
```

### Exibindo valores booleanos:

```php
$ativo = true;
echo $ativo ? "Ativo" : "Inativo";
```

---

## 🧪 7. Conversão com `filter_var` (Segura e recomendada para dados externos)

```php
$entrada = "123.45";
$numero = filter_var($entrada, FILTER_VALIDATE_FLOAT);

if ($numero !== false) {
    echo "Número válido: $numero";
} else {
    echo "Número inválido";
}
```

---

## 📦 8. Conversões Avançadas e Tipagem Estrita

### Com `declare(strict_types=1);`:

No início do arquivo, força coerção **exata** (sem conversão automática):

```php
declare(strict_types=1);

function somar(int $a, int $b): int {
    return $a + $b;
}

echo somar("5", 2); // Erro com strict_types=1
```

---

## 🧠 9. Conversões de [[Objetos]] e [[Arrays]]

### Array para objeto:

```php
$array = ['nome' => 'Carlos', 'idade' => 30];
$obj = (object) $array;

echo $obj->nome; // Carlos
```

### Objeto para array:

```php
$objeto = new stdClass();
$objeto->cidade = "São Paulo";
$array = (array) $objeto;

print_r($array);
```

---

## 🚫 10. Comparações que parecem conversão (mas não são)

```php
var_dump(0 == "abc");  // true (ambos tratados como 0)
var_dump("123abc" == 123); // true (PHP converte "123abc" para 123)
```

> ⚠️ Sempre use `===` (idêntico) para comparar tipos e valores exatamente.

---

## ✅ Conclusão

|Tipo de Conversão|Técnica|Exemplo|
|---|---|---|
|String → int/float|Casting / `intval()` / `floatval()`|`(int) "123"`|
|int/float → string|Concatenar / `strval()`|`strval(10.5)`|
|Qualquer → boolean|`(bool) $valor`|`(bool) "0"` → false|
|Dados externos|`filter_var()`|`filter_var($x, FILTER_VALIDATE_INT)`|
|Comparações seguras|`===`|`"5" === 5` → false|

---
# Métodos Casting 🌰

[[Métodos Auxiliares ao Casting]]