# 🧩 **Métodos Manipulativos de Arrays em [[PHP]] (Com Exemplos Detalhados)**

---

## 1. **`array_walk()`**

A função **`array_walk()`** aplica uma função de **callback** a cada **valor** de um array. Essa função altera o array original, pois **os valores são passados por referência**.

### Sintaxe:

```php
array_walk($array, $callback, $userdata);
```

- **$array**: O array a ser modificado.
    
- **$callback**: A função de callback que será aplicada a cada elemento.
    
- **$userdata** (opcional): Dados adicionais a serem passados para a função de callback.
    

### Exemplo:

```php
<?php
$frutas = ["maçã", "banana", "laranja"];
array_walk($frutas, function(&$item, $key) {
    $item = strtoupper($item); // Modifica o valor por referência
    echo "Chave: $key, Valor: $item\n"; // Acessando a chave
}, "fruta");
print_r($frutas);  // Saída: ["MAÇÃ", "BANANA", "LARANJA"]
?>
```

### Explicação:

- A função de **callback** recebe o valor e a chave, além de um parâmetro extra (`$userdata`) que é passado como "fruta".
    
- O array original é **modificado** diretamente, porque passamos os valores por **referência**.
    

---

## 2. **`array_flip()`**

A função **`array_flip()`** inverte as **chaves e os valores** de um array associativo. A chave se torna o valor e o valor se torna a chave.

### Sintaxe:

```php
array_flip($array);
```

- **$array**: O array associativo a ser invertido.
    

### Exemplo:

```php
<?php
$frutas = ["maçã" => "verde", "banana" => "amarela", "laranja" => "laranja"];
$frutasInvertidas = array_flip($frutas);
print_r($frutasInvertidas);  
// Saída: ["verde" => "maçã", "amarela" => "banana", "laranja" => "laranja"]
?>
```

### Explicação:

- As **chaves** tornam-se os **valores**, e os **valores** tornam-se as **chaves** do array invertido.
    

---

## 3. **`array_merge()`**

A função **`array_merge()`** junta dois ou mais arrays. Os arrays são **combinados**, e o último valor é mantido quando há **chaves duplicadas**.

### Sintaxe:

```php
array_merge($array1, $array2, ...);
```

- **$array1, $array2, ...**: Arrays a serem combinados.
    

### Exemplo:

```php
<?php
$array1 = ["maçã", "banana"];
$array2 = ["laranja", "manga"];
$array3 = ["kiwi", "cabelinho"];

$resultado = array_merge($array1, $array2, $array3);
print_r($resultado);  // Saída: ["maçã", "banana", "laranja", "manga", "kiwi", "cabelinho"]
?>
```

### Explicação:

- **`array_merge()`** combina os arrays **preservando a ordem de inserção** e mantendo os valores de **índices numéricos**.
    

---

## 4. **`array_splice()`**

A função **`array_splice()`** é usada para **remover** ou **substituir** uma parte de um array. Ela também pode ser usada para **adicionar elementos** em um array.

### Sintaxe:

```php
array_splice($array, $offset, $length, $replacement);
```

- **$array**: O array original.
    
- **$offset**: O índice onde a modificação começa.
    
- **$length**: O número de elementos a serem removidos.
    
- **$replacement**: Os elementos que substituirão os removidos (opcional).
    

### Exemplo:

```php
<?php
$frutas = ["maçã", "banana", "laranja", "manga", "kiwi"];
array_splice($frutas, 2, 2, ["abacaxi", "morango"]);
print_r($frutas);  // Saída: ["maçã", "banana", "abacaxi", "morango", "kiwi"]
?>
```

### Explicação:

- A função remove **2 elementos** a partir do índice **2** (removendo `"laranja"` e `"manga"`) e os substitui por **"abacaxi"** e **"morango"**.
    

---

## 5. **`array_intersect()`**

A função **`array_intersect()`** retorna um **novo array** contendo **os elementos comuns** entre dois ou mais arrays. Ela compara apenas os **valores** dos arrays.

### Sintaxe:

```php
array_intersect($array1, $array2, ...);
```

- **$array1, $array2, ...**: Arrays a serem comparados.
    

### Exemplo:

```php
<?php
$array1 = [1, 2, 3, 4];
$array2 = [3, 4, 5, 6];
$resultado = array_intersect($array1, $array2);
print_r($resultado);  // Saída: [2 => 3, 3 => 4]
?>
```

### Explicação:

- A função retorna um array com os **valores comuns** entre os dois arrays. **As chaves** são mantidas do primeiro array.
    

---

## 6. **`array_diff()`**

A função **`array_diff()`** retorna um **novo array** contendo os elementos do **primeiro array** que não estão nos arrays subsequentes.

### Sintaxe:

```php
array_diff($array1, $array2, ...);
```

- **$array1**: O array de referência.
    
- **$array2, ...**: Os arrays que serão comparados com o array de referência.
    

### Exemplo:

```php
<?php
$array1 = [1, 2, 3, 4, 5];
$array2 = [3, 4, 5, 6, 7];
$resultado = array_diff($array1, $array2);
print_r($resultado);  // Saída: [0 => 1, 1 => 2]
?>
```

### Explicação:

- A função retorna os elementos do **`$array1`** que **não estão no `$array2`**.
    

---

## 7. **`array_chunk()`**

A função **`array_chunk()`** divide um array em **partes menores** (ou "pedaços") de um tamanho específico e retorna um **array de arrays**.

### Sintaxe:

```php
array_chunk($array, $size, $preserve_keys = false);
```

- **$array**: O array original.
    
- **$size**: O tamanho do pedaço.
    
- **$preserve_keys**: Define se as chaves originais devem ser preservadas.
    

### Exemplo:

```php
<?php
$array = [1, 2, 3, 4, 5, 6, 7, 8];
$resultado = array_chunk($array, 3);
print_r($resultado);
// Saída: [[1, 2, 3], [4, 5, 6], [7, 8]]
?>
```

### Explicação:

- A função divide o array em **pedaços de 3 elementos** e os retorna em um novo array multidimensional.
    

---

## 8. **`array_search()`**

A função **`array_search()`** retorna a **primeira chave** de um valor dentro de um array. Se o valor não for encontrado, ela retorna **`false`**.

### Sintaxe:

```php
array_search($value, $array, $strict = false);
```

- **$value**: O valor a ser procurado.
    
- **$array**: O array onde a busca será feita.
    
- **$strict**: Se `true`, a comparação será feita também **com o tipo**.
    

### Exemplo:

```php
<?php
$frutas = ["maçã", "banana", "laranja"];
$indice = array_search("banana", $frutas);
echo $indice;  // Saída: 1
?>
```

### Explicação:

- A função retorna o índice do valor procurado no array. Nesse caso, a chave **`1`** é retornada porque **"banana"** está na posição 1 do array.
    

---

## 9. **`array_rand()`**

A função **`array_rand()`** retorna uma **chave aleatória** ou **múltiplas chaves aleatórias** de um array.

### Sintaxe:

```php
array_rand($array, $num = 1);
```

- **$array**: O array do qual a chave será selecionada.
    
- **$num**: O número de chaves aleatórias a serem retornadas.
    

### Exemplo:

```php
<?php
$frutas = ["maçã", "banana", "laranja", "kiwi"];
$chaveAleatoria = array_rand($frutas);
echo $frutas[$chaveAleatoria];  // Saída aleatória: pode ser "maçã", "banana", etc.
?>
```

### Explicação:

- A função retorna uma chave aleatória do array, que é então usada para acessar o valor correspondente.
    

---

## 10. **`array_column()`**

A função **`array_column()`** extrai **todos os valores** de uma coluna específica de um array multidimensional. Isso é útil quando você quer trabalhar apenas com uma parte dos dados.

### Sintaxe:

```php
array_column($array, $column_key, $index_key = null);
```

- **$array**: O array multidimensional.
    
- **$column_key**: A coluna a ser extraída.
    
- **$index_key** (opcional): O índice a ser usado para os novos arrays.
    

### Exemplo:

```php
<?php
$pessoas = [
    ["nome" => "Ana", "idade" => 20],
    ["nome" => "Carlos", "idade" => 22],
    ["nome" => "Maria", "idade" => 21]
];

$nomes = array_column($pessoas, "nome");
print_r($nomes);  // Saída: ["Ana", "Carlos", "Maria"]
?>
```

### Explicação:

- **`array_column()`** extrai a coluna `"nome"` de um array multidimensional e retorna um novo array com os nomes.
    

---

## ✅ **Conclusão sobre Métodos Manipulativos de Arrays em PHP**

PHP fornece uma vasta gama de funções para **manipulação de arrays**, permitindo que você **filtre**, **modifique**, **ordene** e **agrupe** dados de maneira eficiente. As funções abordadas aqui são ferramentas poderosas para trabalhar com arrays, seja para **transformação** de dados ou para **operar** sobre os dados de forma eficiente.

---

Se você quiser, posso complementar com:

- 🧑‍🏫 **Desafios práticos** sobre manipulação de arrays.
    
- 📄 **Cheats
    

heet visual** de funções para manipulação de arrays.

- 💻 **Exemplo prático em PHP** para testar diretamente no seu ambiente.
    

Qual dessas opções você gostaria de explorar? 😄