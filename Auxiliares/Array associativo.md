# 🧩 **Tudo sobre Arrays Associativos em [[PHP]]**

---

## 🔍 **O que são Arrays Associativos?**

Arrays associativos são uma **variação de arrays** onde os índices não são números, mas **chaves nomeadas**. Ou seja, você pode associar cada valor a uma **chave personalizada** (string ou outro tipo de dado) ao invés de usar um índice numérico.

### Exemplo básico:

```php
$pessoa = [
    "nome" => "João",
    "idade" => 30,
    "cidade" => "São Paulo"
];
```

- **"nome"** => "João"
    
- **"idade"** => 30
    
- **"cidade"** => "São Paulo"
    

---

## 🧰 **Como Declarar um Array Associativo**

Em PHP, a forma mais comum de criar um **array associativo** é utilizando **colchetes (`[]`)** ou a função `array()`. Ambas as formas são válidas, mas o uso de colchetes é mais moderno e recomendado.

### 1. **Usando Colchetes (PHP 5.4+)**

```php
$pessoa = [
    "nome" => "Maria",
    "idade" => 25,
    "cidade" => "Rio de Janeiro"
];
```

### 2. **Usando `array()` (PHP 5.3 e anterior)**

```php
$pessoa = array(
    "nome" => "Carlos",
    "idade" => 28,
    "cidade" => "Curitiba"
);
```

### 3. **Definindo índices manualmente**

Além de usar **strings como chaves**, você também pode usar **outros tipos** de dados como chave (inteiro, booleano, etc).

```php
$dados = [
    10 => "dez",
    20 => "vinte",
    30 => "trinta"
];
```

---

## ⚡ **Acessando Elementos de Arrays Associativos**

Você acessa os elementos de um **array associativo** utilizando **chaves nomeadas** dentro de colchetes. Veja o exemplo:

```php
$pessoa = [
    "nome" => "João",
    "idade" => 30,
    "cidade" => "São Paulo"
];

echo $pessoa["nome"];  // Saída: João
echo $pessoa["idade"]; // Saída: 30
```

### Acesso com variáveis (dinâmico):

```php
$chave = "cidade";
echo $pessoa[$chave]; // Saída: São Paulo
```

---

## 🔄 **Operações Comuns com Arrays Associativos**

### 1. **Adicionar elementos**

Para adicionar novos elementos a um array associativo, basta definir a chave e o valor.

```php
$pessoa["email"] = "joao@example.com";  // Adiciona a chave "email"
```

### 2. **Remover elementos**

- **Remover um elemento específico** com `unset()`:
    

```php
unset($pessoa["cidade"]);  // Remove a chave "cidade"
```

### 3. **Alterar valores existentes**

Você pode **alterar** o valor de uma chave já existente simplesmente acessando a chave e atribuindo um novo valor.

```php
$pessoa["idade"] = 31;  // Alterar a idade de João
```

---

## 🧑‍💻 **Iterando Arrays Associativos**

Para **percorrer** arrays associativos, usamos o **`foreach`**, pois ele facilita a iteração tanto das **chaves** quanto dos **valores**.

### Iterando valores:

```php
foreach ($pessoa as $valor) {
    echo $valor . "<br>"; // Saída: João, 30, São Paulo
}
```

### Iterando chaves e valores:

```php
foreach ($pessoa as $chave => $valor) {
    echo "$chave: $valor<br>"; 
}
// Saída:
// nome: João
// idade: 30
// cidade: São Paulo
```

---

## 🔄 **Funções Comuns com Arrays Associativos**

Aqui estão algumas funções nativas que você pode usar para manipular arrays associativos em PHP:

### 1. **`array_keys()`**

Retorna todas as **chaves** do array associativo.

```php
$chaves = array_keys($pessoa);
print_r($chaves);  // Saída: ["nome", "idade", "cidade"]
```

### 2. **`array_values()`**

Retorna todos os **valores** do array associativo.

```php
$valores = array_values($pessoa);
print_r($valores);  // Saída: ["João", 30, "São Paulo"]
```

### 3. **`array_merge()`**

Junta dois ou mais arrays associativos.

```php
$pessoa1 = ["nome" => "Maria", "idade" => 25];
$pessoa2 = ["cidade" => "Rio de Janeiro", "email" => "maria@example.com"];

$pessoa = array_merge($pessoa1, $pessoa2);
print_r($pessoa);  // Saída: ["nome" => "Maria", "idade" => 25, "cidade" => "Rio de Janeiro", "email" => "maria@example.com"]
```

### 4. **`array_replace()`**

Substitui os valores de um array com base nas chaves.

```php
$pessoa1 = ["nome" => "João", "idade" => 30];
$pessoa2 = ["idade" => 31, "cidade" => "São Paulo"];

$pessoa = array_replace($pessoa1, $pessoa2);
print_r($pessoa);  // Saída: ["nome" => "João", "idade" => 31, "cidade" => "São Paulo"]
```

### 5. **`array_merge_recursive()`**

Merge arrays recursivamente. Para arrays associativos com as mesmas chaves, ele vai criar um array dentro de outro.

```php
$array1 = ["a" => "verde", "b" => "azul"];
$array2 = ["a" => "vermelho", "c" => "amarelo"];

$merged = array_merge_recursive($array1, $array2);
print_r($merged);  // Saída: ["a" => ["verde", "vermelho"], "b" => "azul", "c" => "amarelo"]
```

### 6. **`array_flip()`**

Inverte as chaves e valores de um array associativo. Ou seja, os **valores se tornam chaves** e as **chaves se tornam valores**.

```php
$pessoa = ["nome" => "João", "idade" => 30];
$pessoaInvertida = array_flip($pessoa);
print_r($pessoaInvertida); // Saída: ["João" => "nome", 30 => "idade"]
```

### 7. **`array_filter()`**

Filtra os elementos de um array associativo com base em uma função de callback. Exemplo de como filtrar chaves que contenham um valor específico.

```php
$pessoa = ["nome" => "João", "idade" => 30, "cidade" => "São Paulo"];
$filtrado = array_filter($pessoa, function($valor) {
    return is_int($valor);  // Retorna apenas os valores inteiros
});
print_r($filtrado);  // Saída: ["idade" => 30]
```

---

## 🧩 **Exemplo Completo de Arrays Associativos**

Aqui está um exemplo mais completo, usando várias operações em um array associativo:

```php
<?php
// Criando um array associativo
$pessoa = [
    "nome" => "Carlos",
    "idade" => 28,
    "cidade" => "Curitiba"
];

// Adicionando um novo elemento
$pessoa["email"] = "carlos@example.com";

// Alterando um valor
$pessoa["idade"] = 29;

// Removendo um elemento
unset($pessoa["cidade"]);

// Iterando sobre o array
foreach ($pessoa as $chave => $valor) {
    echo "$chave: $valor<br>";
}

// Contando o número de elementos
echo "Número de elementos: " . count($pessoa);
?>
```

---

## ✅ **Conclusão sobre Arrays Associativos em PHP**

- **Arrays associativos** são essenciais para armazenar dados onde as **chaves nomeadas** têm mais significado do que números.
    
- São **fáceis de manipular** e podem ser combinados com outras funções nativas do PHP para tarefas como **merge**, **substituição**, **filtragem** e **inversão**.
    
- **Iteração** de arrays associativos com `foreach` é direta e intuitiva, permitindo que você acesse tanto as **chaves** quanto os **valores**.
    

---
