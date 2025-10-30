# 🧩 **Arrays Indexados em [[PHP]]**

---

## 🔍 **O que são Arrays Indexados?**

Em PHP, um **array indexado** é um tipo de array em que cada **elemento tem um índice numérico**, que é atribuído automaticamente ou manualmente. O índice de um array indexado começa em 0 (zero) por padrão.

Exemplo básico de um array indexado:

```php
$frutas = ["maçã", "banana", "laranja"];
```

No exemplo acima:

- **Índice 0** => "maçã"
    
- **Índice 1** => "banana"
    
- **Índice 2** => "laranja"
    

---

## 🧰 **Como Declarar um Array Indexado**

Existem várias formas de criar arrays indexados em PHP. A maneira mais comum é utilizando **colchetes** ou a função `array()` (mais antiga):

### 1. **Usando Colchetes** (PHP 5.4+)

```php
$frutas = ["maçã", "banana", "laranja"];
```

### 2. **Usando `array()`** (PHP 5.3 e anterior)

```php
$frutas = array("maçã", "banana", "laranja");
```

### 3. **Definindo índices manualmente**

Você pode **atribuir índices personalizados** ao criar o array:

```php
$idade = [0 => 18, 1 => 20, 2 => 22];
```

### 4. **Arrays com índices automáticos**

Quando não especificamos o índice, o PHP **atribui automaticamente os índices** começando de 0:

```php
$nomes = ["Ana", "Bruno", "Carlos"];
```

Neste caso, o PHP atribui automaticamente:

- **Índice 0** => "Ana"
    
- **Índice 1** => "Bruno"
    
- **Índice 2** => "Carlos"
    

---

## ⚡ **Acessando Elementos de Arrays Indexados**

Os elementos de um array indexado são acessados por meio de seus **índices**. O índice pode ser um número (inteiro).

### Acesso a um valor específico:

```php
$frutas = ["maçã", "banana", "laranja"];
echo $frutas[0];  // Saída: maçã
echo $frutas[1];  // Saída: banana
```

### Acesso com índices maiores (por exemplo, se você adicionar mais elementos):

```php
$frutas[] = "manga";
echo $frutas[3];  // Saída: manga
```

---

## 🔄 **Operações Comuns com Arrays Indexados**

### 1. **Adicionar elementos**

Você pode adicionar elementos a um array indexado de várias maneiras:

- **Adicionar ao final do array** com `[]`:
    

```php
$frutas[] = "abacaxi";
```

- **Usando `array_push()`**:
    

```php
array_push($frutas, "pera");
```

### 2. **Remover elementos**

Você pode remover o último ou o primeiro elemento de um array:

- **Remover o último elemento** com `array_pop()`:
    

```php
array_pop($frutas);  // Remove "pera"
```

- **Remover o primeiro elemento** com `array_shift()`:
    

```php
array_shift($frutas);  // Remove "maçã"
```

- **Remover um elemento específico** com `unset()`:
    

```php
unset($frutas[1]);  // Remove "banana"
```

### 3. **Alterar um valor existente**

Você pode facilmente alterar um valor de um array indexado, acessando o índice desejado:

```php
$frutas[1] = "kiwi";  // Substitui "banana" por "kiwi"
```

---

## 📊 **Contando o Número de Elementos**

Você pode contar o número de elementos de um array indexado usando a função `count()`:

```php
$frutas = ["maçã", "banana", "laranja"];
echo count($frutas);  // Saída: 3
```

---

## 🛠️ **Funções Úteis para Arrays Indexados**

Aqui estão algumas das funções nativas do PHP que você pode usar para manipular arrays indexados:

|Função|Descrição|
|---|---|
|`array_merge()`|Junta dois ou mais arrays|
|`array_reverse()`|Inverte a ordem dos elementos do array|
|`array_slice()`|Retorna uma parte do array (subarray)|
|`array_search()`|Procura um valor no array e retorna a chave correspondente|
|`array_unique()`|Remove valores duplicados de um array|
|`array_map()`|Aplica uma função a cada elemento do array|
|`array_filter()`|Filtra os elementos do array com base em uma função de filtro|
|`array_splice()`|Remove ou substitui uma parte do array|

### Exemplo de `array_merge()`

```php
$array1 = ["maçã", "banana"];
$array2 = ["laranja", "uva"];

$array3 = array_merge($array1, $array2);
print_r($array3);  // Saída: ["maçã", "banana", "laranja", "uva"]
```

---

## 🧠 **Iterando Arrays Indexados**

O método mais comum de iteração em arrays indexados é usando o **`foreach`**.

### Usando `foreach`:

```php
$frutas = ["maçã", "banana", "laranja"];

foreach ($frutas as $fruta) {
    echo $fruta . "<br>";  // "maçã", "banana", "laranja"
}
```

Caso você queira também acessar as **chaves (índices)** do array:

### Acessando chave e valor com `foreach`:

```php
foreach ($frutas as $indice => $fruta) {
    echo "Índice: $indice - Valor: $fruta<br>";
}
```

---

## 🧩 **Arrays Indexados e Multidimensionais**

Você pode ter **arrays dentro de arrays**, criando **arrays multidimensionais**.

### Exemplo de Array Multidimensional:

```php
$alunos = [
    ["nome" => "Ana", "idade" => 20],
    ["nome" => "Carlos", "idade" => 22]
];

echo $alunos[0]["nome"]; // Saída: Ana
echo $alunos[1]["idade"]; // Saída: 22
```

---

## 🚨 **Observações Importantes sobre Arrays Indexados**

- **Arrays em PHP são dinâmicos**: você pode adicionar ou remover elementos a qualquer momento, e o PHP irá automaticamente **ajustar os índices** conforme necessário.
    
- **Índices começam em 0**: a contagem de elementos em arrays indexados sempre começa no índice 0.
    
- **Tamanho do array**: o tamanho do array pode ser alterado dinamicamente, por exemplo, com funções como `array_push()` e `unset()`.
    
- **Arrays podem ter índices não sequenciais**: você pode acessar um índice específico de um array sem a necessidade de manter a sequência de índices.
    

---

## 🧩 **Exemplo Completo de Array Indexado**

Aqui está um exemplo que utiliza vários conceitos de **arrays indexados**:

```php
<?php
// Declaração de array
$frutas = ["maçã", "banana", "laranja"];

// Adicionando elementos
$frutas[] = "kiwi";
array_push($frutas, "manga");

// Removendo elementos
array_pop($frutas);  // Remove o último elemento
array_shift($frutas); // Remove o primeiro elemento

// Alterando elementos
$frutas[1] = "morango";

// Iterando o array
foreach ($frutas as $indice => $fruta) {
    echo "Índice $indice: $fruta<br>";
}

// Contando o número de elementos
echo "Total de frutas: " . count($frutas) . "<br>";
?>
```

---

## ✅ **Conclusão sobre Arrays Indexados em PHP**

Arrays indexados em PHP são uma maneira **flexível** e **dinâmica** de armazenar dados. Eles são especialmente úteis quando a ordem dos elementos é importante e não há necessidade de associar chaves nomeadas aos elementos.

Com funções poderosas e simples de usar, você pode facilmente **acessar**, **modificar**, **ordenar** e **manipular** seus arrays indexados, tornando-os um recurso essencial para o desenvolvimento em PHP.