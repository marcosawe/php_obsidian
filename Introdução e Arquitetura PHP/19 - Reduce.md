# 🧩 **Tudo sobre `reduce` em [[PHP]]**

---

## 🔍 **O que é `reduce`?**

Em PHP, o conceito de **`reduce`** é implementado pela função **`array_reduce()`**. Ela permite que você **reduza um array a um único valor**. A redução é feita aplicando uma **função acumuladora** em todos os elementos do array. Essa função **acumula** os valores conforme percorre o array.

A função **`array_reduce()`** é muito útil em cenários onde você precisa calcular algo como uma **soma**, **média**, ou qualquer outra operação que envolva **agregar** os valores de um array.

### A sintaxe básica de `array_reduce()`:

```php
array_reduce(array $array, callable $callback, mixed $initial = null)
```

- **$array**: O array a ser reduzido.
    
- **$callback**: A função de callback (que será aplicada a cada elemento do array).
    
- **$initial**: O valor inicial para o acumulador (opcional).
    

### Como funciona?

- A **função de callback** recebe dois parâmetros: o **acumulador** (que vai armazenar o valor acumulado) e o **valor atual** do array.
    
- O **valor inicial** do acumulador pode ser definido. Caso não seja, o primeiro valor do array será usado.
    

---

## 🧰 **Usando `array_reduce()`**

### Exemplo Básico: Somando os Elementos de um Array

Vamos começar com um exemplo simples para **somar os elementos** de um array.

```php
<?php
$numeros = [1, 2, 3, 4, 5];

// Função de callback para somar os valores
$soma = array_reduce($numeros, function($acumulador, $valor) {
    return $acumulador + $valor;
}, 0); // 0 é o valor inicial do acumulador

echo $soma; // Saída: 15
?>
```

### Explicação:

- A função de callback `(function($acumulador, $valor) {...})` soma os valores do array.
    
- O acumulador começa em `0` (valor inicial).
    
- O resultado é a soma de todos os elementos do array: `1 + 2 + 3 + 4 + 5 = 15`.
    

---

## 🔄 **Usando `array_reduce()` para operações mais complexas**

Você pode realizar operações mais complexas, como **cálculo de média**, **fusão de arrays**, ou **transformação de dados**.

### Exemplo 1: Calculando a Média de um Array

```php
<?php
$numeros = [2, 4, 6, 8, 10];

// Função de callback para calcular a soma
$soma = array_reduce($numeros, function($acumulador, $valor) {
    return $acumulador + $valor;
}, 0);

// Calculando a média
$media = $soma / count($numeros);
echo $media; // Saída: 6
?>
```

### Explicação:

- Primeiramente, somamos todos os valores do array usando `array_reduce()`.
    
- Depois, calculamos a média dividindo a soma pelo número total de elementos do array.
    

---

### Exemplo 2: Concatenando Strings

Imagine que você tenha um array de palavras e queira **concatená-las** para formar uma frase.

```php
<?php
$palavras = ["Olá", "mundo", "como", "vai", "você?"];

$frase = array_reduce($palavras, function($acumulador, $valor) {
    return $acumulador . " " . $valor;
});

echo $frase; // Saída: "Olá mundo como vai você?"
?>
```

### Explicação:

- A função de callback vai concatenando cada **valor do array** ao acumulador.
    
- O resultado final é uma **string concatenada**.
    

---

## 🧑‍💻 **Funções Avançadas com `array_reduce()`**

### 1. **Usando `array_reduce()` para Agrupar Dados**

Vamos imaginar que você tem uma lista de compras e deseja **agrupar os itens por categoria**:

```php
<?php
$compras = [
    ["item" => "maçã", "categoria" => "frutas"],
    ["item" => "banana", "categoria" => "frutas"],
    ["item" => "arroz", "categoria" => "grãos"],
    ["item" => "feijão", "categoria" => "grãos"]
];

// Agrupando os itens por categoria
$itensAgrupados = array_reduce($compras, function($acumulador, $compra) {
    $acumulador[$compra["categoria"]][] = $compra["item"];
    return $acumulador;
}, []);  // O valor inicial é um array vazio

print_r($itensAgrupados);
```

### Saída:

```php
Array
(
    [frutas] => Array
        (
            [0] => maçã
            [1] => banana
        )

    [grãos] => Array
        (
            [0] => arroz
            [1] => feijão
        )
)
```

### Explicação:

- A função de callback agrupa os **itens** com base na **categoria**.
    
- O acumulador começa como um array vazio e vai sendo preenchido com os itens agrupados por categoria.
    

---

## 🧠 **Boas Práticas e Considerações**

- **Funções de Callback**: Use **funções anônimas** ou **nomeadas** para realizar as operações desejadas.
    
- **Valor inicial**: Sempre que possível, defina um **valor inicial** apropriado para o acumulador, especialmente quando você trabalha com tipos de dados diferentes (ex: `0` para números, `[]` para arrays).
    
- **Evite alterações no array durante a iteração**: O `array_reduce()` percorre o array e **não altera o array original**. Para alterações em tempo real, considere o uso de `array_map()` ou `array_walk()`.
    

---

## 🚨 **Limitações de `array_reduce()`**

Embora o `array_reduce()` seja poderoso, ele tem algumas limitações que você deve considerar:

1. **Não tem acesso direto ao índice**: Você não pode acessar o índice do array no `array_reduce()` como faria com `foreach`.
    
2. **Desempenho**: Para arrays grandes, o `array_reduce()` pode ser mais lento que outras abordagens como `foreach`, devido ao acúmulo de valores.
    

---

## 📚 **Exemplos Avançados de `array_reduce()`**

### 1. **Calculando a soma de uma lista de números positivos e negativos**

```php
<?php
$numeros = [10, -2, 5, -1, 3, -4];

$somaPositivos = array_reduce($numeros, function($acumulador, $valor) {
    return $valor > 0 ? $acumulador + $valor : $acumulador;
}, 0);

echo $somaPositivos;  // Saída: 18 (10 + 5 + 3)
?>
```

### 2. **Calculando o Produto de Todos os Elementos**

```php
<?php
$numeros = [1, 2, 3, 4];

$produto = array_reduce($numeros, function($acumulador, $valor) {
    return $acumulador * $valor;
}, 1);  // O valor inicial é 1 (neutro para multiplicação)

echo $produto;  // Saída: 24 (1 * 2 * 3 * 4)
?>
```

---

## ✅ **Conclusão sobre `reduce` em PHP**

A função **`array_reduce()`** é uma ferramenta poderosa para **agregar valores** de um array em PHP. Ela permite que você:

- Realize **operações acumulativas** como soma, produto, concatenação, e muito mais.
    
- Trabalhe com **arrays multidimensionais** para agrupar dados, calcular médias, ou outras transformações complexas.
    
- Aplique **funções de callback** para transformar os dados de maneira simples e eficiente.
    

Com ela, você pode escrever código mais conciso e funcional ao processar dados, substituindo laços complexos por uma única chamada.
