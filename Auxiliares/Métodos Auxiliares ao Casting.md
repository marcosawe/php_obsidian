# 🛠️ Métodos Auxiliares ao Casting em PHP

---

## 🔎 **1. Validação de Tipos**

Estas funções ajudam a verificar o tipo real de um valor antes de convertê-lo.

|Função|Descrição|
|---|---|
|`is_int($var)`|Retorna `true` se for inteiro|
|`is_float($var)`|Retorna `true` se for número com decimal|
|`is_numeric($var)`|Retorna `true` se for número ou string numérica|
|`is_bool($var)`|Retorna `true` se for booleano|
|`is_string($var)`|Retorna `true` se for string|
|`is_array($var)`|Retorna `true` se for array|
|`is_object($var)`|Retorna `true` se for objeto|
|`gettype($var)`|Retorna o tipo como string (ex: `"integer"`, `"string"`)|

### Exemplo:

```php
$entrada = "123";

if (is_numeric($entrada)) {
    echo "Valor numérico válido!";
}
```

---

## 🧪 **2. Conversões com Filtros Seguros**

`filter_var()` permite validar e converter valores com segurança:

```php
$int = filter_var("123", FILTER_VALIDATE_INT);
$float = filter_var("3.14", FILTER_VALIDATE_FLOAT);
$bool = filter_var("true", FILTER_VALIDATE_BOOLEAN, FILTER_NULL_ON_FAILURE);
```

### Filtros comuns:

|Filtro|Descrição|
|---|---|
|`FILTER_VALIDATE_INT`|Inteiro válido|
|`FILTER_VALIDATE_FLOAT`|Float válido|
|`FILTER_VALIDATE_BOOLEAN`|Booleano (retorna `true`, `false` ou `null`)|
|`FILTER_SANITIZE_NUMBER_INT`|Remove caracteres não numéricos|
|`FILTER_SANITIZE_STRING`|Limpa string de tags HTML|

---

## 🔁 **3. Conversão de Valores Nativos**

|Função|Descrição|
|---|---|
|`intval($x)`|Converte para inteiro|
|`floatval($x)`|Converte para ponto flutuante|
|`boolval($x)`|Converte para booleano|
|`strval($x)`|Converte para string|
|`(int)`, `(float)`|Cast direto entre tipos|

```php
$numero = intval("100.99"); // 100
$real = floatval("100.99"); // 100.99
$flag = boolval("0");       // false
```

---

## 📐 **4. Arredondamento e Formatação Numérica**

|Função|Descrição|
|---|---|
|`round($num, casas)`|Arredonda com casas decimais|
|`ceil($num)`|Arredonda **para cima**|
|`floor($num)`|Arredonda **para baixo**|
|`number_format($num)`|Formata com separadores de milhar|
|`sprintf()`|Formatação estilo C para strings e números|

```php
$valor = 1234.5678;
echo number_format($valor, 2, ',', '.'); // 1.234,57
```

---

## 🔣 **5. Manipulação de Strings Numéricas**

|Função|Descrição|
|---|---|
|`trim($x)`|Remove espaços e quebras de linha|
|`preg_replace()`|Remove caracteres com regex|
|`explode()`|Quebra string em array|
|`implode()`|Junta valores em uma string|
|`substr()`|Recorte de string|

### Exemplo:

```php
$entrada = " R$ 1.234,56 ";
$limpo = preg_replace("/[^\d,]/", "", trim($entrada)); // "1234,56"
```

---

## ⚠️ **6. Comparação Segura e Tipagem Estrita**

|Função / Operador|Descrição|
|---|---|
|`===`|Compara tipo e valor (seguro)|
|`!==`|Diferente com verificação de tipo|
|`declare(strict_types=1);`|Exige tipos exatos nas funções|

---

## 🧬 **7. Conversão entre Arrays e Objetos**

|Função|Descrição|
|---|---|
|`(object) $array`|Converte array para objeto genérico|
|`(array) $obj`|Converte objeto para array associativo|
|`json_encode()`|Converte qualquer estrutura para JSON|
|`json_decode($json, true)`|Converte JSON para array|

---

## 🧰 **8. Misc. – Ajudas diversas para validação e manipulação**

|Função|Descrição|
|---|---|
|`empty($x)`|Verifica se está "vazio"|
|`isset($x)`|Verifica se está definido e não é `null`|
|`is_null($x)`|Verifica se é exatamente `null`|
|`print_r()` / `var_dump()`|Debug rápido de valores e tipos|

---

## ✅ Conclusão

Estas funções **complementam e fortalecem o uso de casting em PHP**, permitindo:

- **Conversão segura e validada**
- **Manipulação pré-casting** (ex: limpar string antes de virar número)
- **Análise de tipo antes de operar**
- **Formatação e apresentação adequada de dados convertidos**
