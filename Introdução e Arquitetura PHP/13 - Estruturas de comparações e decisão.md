# 🧠 **Comparações e Decisões em [[PHP]] (até PHP 8.4)**

---

## ✅ 1. Tabela Geral de Operadores de Comparação

|Operador|Nome Técnico|Compara o quê?|Retorno|
|---|---|---|---|
|`==`|Igual|Valor (com coerção de tipo)|`true`/`false`|
|`===`|Idêntico|Valor **e** tipo|`true`/`false`|
|`!=`|Diferente|Valor (com coerção)|`true`/`false`|
|`<>`|Diferente (alternativo)|Igual a `!=`|`true`/`false`|
|`!==`|Não idêntico|Valor ou tipo diferente|`true`/`false`|
|`>`|Maior que|Números, strings ordenáveis|`true`/`false`|
|`<`|Menor que|""|`true`/`false`|
|`>=`|Maior ou igual|""|`true`/`false`|
|`<=`|Menor ou igual|""|`true`/`false`|
|`<=>`|Spaceship (comparador)|Retorna `-1`, `0`, `1`|`int`|

> 🔍 PHP 8+: comparações entre **número e string não numérica** retornam `false` (não são forçadas para número!).

---

## 🧪 2. Exemplos com Operadores

```php
$a = 5;
$b = "5";

var_dump($a == $b);   // true  (coerção de tipo)
var_dump($a === $b);  // false (int !== string)

var_dump($a != $b);   // false
var_dump($a !== $b);  // true

var_dump($a > 3);     // true
var_dump($a <= 5);    // true

// Spaceship
echo 3 <=> 5; // -1
echo 5 <=> 5; // 0
echo 7 <=> 5; // 1
```

---

## 🔡 3. Comparações de Strings

### Case-sensitive:

```php
var_dump("php" === "PHP"); // false
```

### Ignorando caixa:

```php
if (strcasecmp("php", "PHP") === 0) {
    echo "Iguais (ignorado case)";
}
```

### Ordem alfabética:

```php
$result = strcmp("abacate", "banana"); // -1 → "abacate" vem antes
```

---

## 👤 4. Comparações de Objetos

```php
class Pessoa { public string $nome; }

$p1 = new Pessoa(); $p1->nome = "Ana";
$p2 = new Pessoa(); $p2->nome = "Ana";

var_dump($p1 == $p2);   // true (mesmo conteúdo)
var_dump($p1 === $p2);  // false (objetos diferentes)
```

---

## 🔁 5. Estruturas Condicionais

### 🟦 `if / else / elseif`

```php
$idade = 20;

if ($idade >= 18) {
    echo "Maior de idade";
} elseif ($idade >= 16) {
    echo "Pode votar";
} else {
    echo "Menor de idade";
}
```

---

### 🟩 `switch`

Melhor para comparar um **único valor fixo** com múltiplas opções:

```php
$cor = "azul";

switch ($cor) {
    case "vermelho":
        echo "Cor quente";
        break;
    case "azul":
    case "verde":
        echo "Cor fria";
        break;
    default:
        echo "Cor indefinida";
}
```

---

### 🟨 `match` (PHP 8.0+)

Mais seguro e expressivo que `switch`:

```php
$nota = 8;

$resultado = match (true) {
    $nota >= 9 => "Excelente",
    $nota >= 7 => "Bom",
    $nota >= 5 => "Regular",
    default    => "Reprovado"
};

echo $resultado;
```

Ou com valor direto:

```php
$status = match ($codigoHttp) {
    200 => "OK",
    404 => "Não encontrado",
    500 => "Erro interno",
};
```

---

## ⚠️ 6. Cuidados com Comparações

### Comparação entre número e string **não numérica**:

```php
var_dump(0 == "abc");    // false em PHP 8+ (true em versões anteriores!)
```

### Comparações inseguras:

```php
$passwordInput = "0";
$stored = false;

if ($passwordInput == $stored) {
    echo "Autenticado"; // ⚠️ erro lógico! (0 == false)
}
```

➡️ Use `===` sempre que possível!

---

## ✅ 7. Resumo: quando usar o quê

|Caso|Recomendado|
|---|---|
|Comparar valores com segurança|`===` e `!==`|
|Comparar objetos|`==` para conteúdo, `===` para referência|
|Múltiplas opções fixas|`switch` ou `match`|
|Lógica condicional com expressões|`if / elseif / else`|
|Ordenação ou classificação|Operador `<=>` (spaceship)|
|Strings com ou sem case|`strcmp()` / `strcasecmp()`|

---

## 🧩 8. Exemplo Consolidado

```php
$usuario = [
    'nome' => 'Carlos',
    'idade' => 20,
    'status' => true,
];

if ($usuario['idade'] >= 18 && $usuario['status'] === true) {
    echo "Usuário ativo e maior de idade\n";
}

switch ($usuario['nome']) {
    case "Carlos":
        echo "Olá, Carlos!\n";
        break;
    default:
        echo "Usuário não identificado\n";
}

$nivel = 3;
echo match ($nivel) {
    1 => "Básico",
    2 => "Intermediário",
    3 => "Avançado",
    default => "Desconhecido"
};
```

---

## 📌 Considerações Finais

- Comparação segura = `===`
- Comparação lógica = `if`, `switch`, `match`
- Comparação ordenada = `<`, `>`, `<=>`
- Comparação com coerção = use com cautela
- PHP 8+ mudou o comportamento entre string não numérica e número

---