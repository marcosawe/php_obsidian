# 🧩 **Tudo sobre `map` em [[PHP]]**

---

## 🔍 **O que é `map` em PHP?**

O conceito de **map** envolve **aplicar uma função a cada elemento de uma coleção** (como um array) e retornar um **novo array** com os valores alterados pela função aplicada.

Em PHP, isso é implementado principalmente pela função **`array_map()`**.

---

## 🧰 **Usando `array_map()`**

A função **`array_map()`** permite aplicar uma **função de callback** a **cada elemento** de um ou mais arrays. Ela retorna um novo array com os valores alterados.

### 📚 Sintaxe:

```php
array_map(callable $callback, array $array1, array $array2 = ?)
```

- **$callback**: A função que será aplicada a cada elemento.
    
- **$array1, $array2, ...**: Um ou mais arrays a serem mapeados.
    

### Exemplo básico de uso com `array_map()`:

```php
<?php
$numeros = [1, 2, 3, 4, 5];
$quadrados = array_map(function($n) {
    return $n * $n;
}, $numeros);

print_r($quadrados);  // Saída: [1, 4, 9, 16, 25]
?>
```

### Explicação:

- A função anônima `(function($n) { return $n * $n; })` é aplicada a cada **elemento do array**.
    
- O retorno de `array_map()` é um novo array, onde cada valor foi alterado pela função.
    

---

## 📌 **Exemplo com Função Nomeada**

Você também pode passar uma função nomeada para o `array_map()`, o que pode ser útil para **funções reutilizáveis**.

### Exemplo com função nomeada:

```php
<?php
function multiplicarPor2($n) {
    return $n * 2;
}

$numeros = [1, 2, 3, 4, 5];
$resultado = array_map("multiplicarPor2", $numeros);

print_r($resultado);  // Saída: [2, 4, 6, 8, 10]
?>
```

---

## 🔄 **Usando `array_map()` com múltiplos arrays**

A função `array_map()` também permite que você passe **vários arrays** e combine seus valores conforme necessário, aplicando uma função a cada conjunto de elementos.

### Exemplo com múltiplos arrays:

```php
<?php
$nomes = ["Ana", "Carlos", "Maria"];
$idades = [20, 22, 21];

$resultado = array_map(function($nome, $idade) {
    return "$nome tem $idade anos";
}, $nomes, $idades);

print_r($resultado);  // Saída: ["Ana tem 20 anos", "Carlos tem 22 anos", "Maria tem 21 anos"]
?>
```

### Explicação:

- A função de callback agora recebe dois parâmetros, um de cada array.
    
- O PHP vai combinar os elementos dos arrays pelo índice e aplicar a função a cada par de valores.
    

---

## 🧠 **Usando `array_map()` com Objetos**

Embora `array_map()` seja geralmente usado com arrays simples, você também pode usá-lo para manipular **arrays de objetos**.

### Exemplo com objetos:

```php
<?php
class Pessoa {
    public $nome;
    public $idade;

    public function __construct($nome, $idade) {
        $this->nome = $nome;
        $this->idade = $idade;
    }

    public function saudacao() {
        return "Olá, meu nome é " . $this->nome . " e tenho " . $this->idade . " anos.";
    }
}

$pessoas = [
    new Pessoa("Ana", 20),
    new Pessoa("Carlos", 22),
    new Pessoa("Maria", 21)
];

$saudacoes = array_map(function($pessoa) {
    return $pessoa->saudacao();
}, $pessoas);

print_r($saudacoes);
// Saída: ["Olá, meu nome é Ana e tenho 20 anos.", "Olá, meu nome é Carlos e tenho 22 anos.", "Olá, meu nome é Maria e tenho 21 anos."]
?>
```

---

## 🧩 **Usando `array_map()` com Funções de Callback Complexas**

Você também pode usar funções de callback mais complexas e utilizar **funções anônimas** (closures) para criar **transformações dinâmicas** sobre os valores dos arrays.

### Exemplo avançado de `array_map()` com `array_filter()`:

Imagine que você tenha um array de números e quer filtrar apenas os números pares e, em seguida, multiplicá-los por 3. Você pode usar uma combinação de `array_filter()` e `array_map()`:

```php
<?php
$numeros = [1, 2, 3, 4, 5, 6];

$paresMultiplicados = array_map(function($n) {
    return $n * 3;
}, array_filter($numeros, function($n) {
    return $n % 2 == 0;  // Filtra os números pares
}));

print_r($paresMultiplicados);  // Saída: [6, 12, 18]
?>
```

### Explicação:

- **`array_filter()`** filtra os números pares.
    
- **`array_map()`** aplica a multiplicação por 3 a cada número par filtrado.
    

---

## 💡 **Funções relacionadas ao `map` em PHP**

Embora o `array_map()` seja o método principal de mapeamento, algumas outras funções podem ser úteis em diferentes cenários:

### 1. **`array_walk()`**

Permite que você modifique um array **por referência** (ou seja, as mudanças são feitas no próprio array original).

```php
<?php
$frutas = ["maçã", "banana", "laranja"];
array_walk($frutas, function(&$item) {
    $item = strtoupper($item);
});

print_r($frutas);  // Saída: ["MAÇÃ", "BANANA", "LARANJA"]
?>
```

### 2. **`array_filter()`**

Como mostrado anteriormente, você pode usar `array_filter()` para **filtrar** elementos de um array com base em uma função de callback.

### 3. **`array_reduce()`**

Embora não seja um mapeamento direto, `array_reduce()` pode ser útil para reduzir um array a um único valor, usando uma função de callback que "acumula" o resultado.

```php
<?php
$numeros = [1, 2, 3, 4, 5];
$soma = array_reduce($numeros, function($carry, $item) {
    return $carry + $item;
}, 0);

echo $soma;  // Saída: 15
?>
```

---

## 🧑‍🏫 **Conclusão sobre `map` em PHP**

A função **`array_map()`** é uma das ferramentas mais poderosas em PHP para **transformar** arrays de maneira eficiente e limpa. Ela é especialmente útil quando você precisa **aplicar a mesma operação a cada elemento** de um array ou de vários arrays simultaneamente.

- **Funciona com arrays simples e multidimensionais**.
    
- Pode **combinar múltiplos arrays** com diferentes **tipos de dados**.
    
- Junto com funções como **`array_walk()`**, **`array_filter()`**, e **`array_reduce()`**, o PHP oferece uma excelente caixa de ferramentas para **manipulação de dados**.
    

Com isso, você pode transformar arrays, objetos, e dados de forma eficiente e legível.

---
