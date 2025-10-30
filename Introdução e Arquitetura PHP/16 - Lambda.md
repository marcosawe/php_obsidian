As **funções lambda** em PHP são funções **anônimas**, ou seja, **funções sem nome**, que podem ser usadas como valores. Elas são frequentemente passadas como parâmetros para outras funções, permitindo uma forma mais flexível de manipulação de dados, especialmente quando você precisa de uma função simples para realizar uma tarefa específica.

---

## 🧑‍💻 **O que são Funções Lambda em [[PHP]]?**

Em PHP, uma **função lambda** é uma função anônima que pode ser criada dinamicamente e utilizada onde uma função regular seria esperada. Elas permitem uma abordagem mais **compacta** e **flexível** para resolver problemas específicos, sem a necessidade de criar funções nomeadas. Funções lambda são particularmente úteis em **funções de callback**.

---

## 🧰 **Sintaxe de Funções Lambda**

Em PHP, uma função lambda é criada usando a palavra-chave **`function`** sem especificar um nome para a função. Aqui está a **sintaxe básica**:

```php
$funcao = function($parametro) {
    return $parametro * 2;
};
```

### Explicação:

- **$funcao** é uma variável que armazena a função lambda.
    
- A função lambda recebe um **parâmetro** e retorna o **valor dobrado** desse parâmetro.
    

### Para chamar a função:

```php
echo $funcao(5);  // Saída: 10
```

---

## 🔄 **Comportamento das Funções Lambda em PHP**

### 1. **Escopo das Funções Lambda (Closures)**

Funções lambda em PHP são, na verdade, **closures** (fechamentos). Ou seja, elas **podem capturar variáveis do escopo onde foram definidas**. Isso é chamado de **binding de variáveis**. O PHP permite que variáveis de escopo externo sejam usadas dentro de uma função lambda, **mesmo após o término da execução do escopo externo**.

### Exemplo de escopo de variáveis (captura do escopo externo):

```php
$numero = 2;
$funcao = function($x) use ($numero) {
    return $x * $numero;
};

echo $funcao(3);  // Saída: 6
```

- **`use ($numero)`**: Aqui, a variável `$numero` do escopo externo é **capturada e utilizada** dentro da função lambda.
    
- **$funcao(3)**: Passa `3` para o parâmetro `$x`, e a função retorna **3 * 2** (já que `$numero` é 2).
    

### 2. **Referência de variáveis com `use`**

Você também pode passar uma **variável por referência** para a função lambda, permitindo que você modifique o valor da variável **fora da função**.

### Exemplo com referência:

```php
$numero = 2;
$funcao = function() use (&$numero) {
    $numero++;
};

$funcao();
echo $numero;  // Saída: 3
```

- **`use (&$numero)`**: A variável `$numero` é passada por **referência**. Isso significa que qualquer alteração feita dentro da função também afetará a variável externa.
    

---

## 🧩 **Funções Lambda em Funções de Ordem Superior**

Uma característica poderosa das funções lambda é que elas podem ser usadas como **funções de ordem superior**. Isso significa que elas podem ser passadas como **parâmetros** para outras funções.

### Exemplo de uso com `array_map()`:

Aqui está um exemplo onde usamos uma **função lambda** dentro da função `array_map()`, que aplica a função a cada item de um array:

```php
$numeros = [1, 2, 3, 4, 5];
$quadrados = array_map(function($n) {
    return $n * $n;
}, $numeros);

print_r($quadrados);  // Saída: [1, 4, 9, 16, 25]
```

- **`array_map()`** aplica a **função lambda** a cada elemento de `$numeros`, retornando um **novo array** com os resultados.
    

---

## 🔧 **Exemplo Completo de Funções Lambda**

Aqui está um exemplo mais completo, que mostra como usar funções lambda com funções de **ordem superior** como `array_filter()`, `array_map()`, e outras funções úteis de manipulação de arrays.

### Exemplo: Usando `array_map()`, `array_filter()` e `array_reduce()` com funções lambda:

```php
<?php
$numeros = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];

// Usando lambda com array_map() para multiplicar por 2
$dobrados = array_map(function($n) {
    return $n * 2;
}, $numeros);
print_r($dobrados); // [2, 4, 6, 8, 10, 12, 14, 16, 18, 20]

// Usando lambda com array_filter() para filtrar números pares
$pares = array_filter($numeros, function($n) {
    return $n % 2 == 0;
});
print_r($pares); // [2, 4, 6, 8, 10]

// Usando lambda com array_reduce() para somar os números
$soma = array_reduce($numeros, function($carry, $item) {
    return $carry + $item;
}, 0);
echo "Soma: " . $soma; // Saída: Soma: 55
?>
```

### Explicação:

- **`array_map()`**: Aplica a função que **multiplica por 2** em todos os elementos do array.
    
- **`array_filter()`**: Filtra os números pares usando uma função lambda.
    
- **`array_reduce()`**: Reduz o array a um único valor (neste caso, a soma dos elementos), usando uma função de acumulação (callback).
    

---

## 🧑‍💻 **Diferença entre Funções Lambda e Funções Nomeadas**

A principal diferença entre **funções lambda** e **funções nomeadas** em PHP está no fato de que as funções **lambda** são **anônimas** e **podem ser usadas como valores**, enquanto as funções nomeadas têm um nome fixo e são usadas como funções convencionais. As funções lambda têm algumas vantagens, como:

1. **Flexibilidade**: Podem ser passadas como parâmetros e usadas em tempo de execução.
    
2. **Simplicidade**: São ideais para operações simples, sem a necessidade de criar uma função completa.
    
3. **Escopo dinâmico**: Podem capturar variáveis do **escopo onde foram definidas**, permitindo maior flexibilidade.
    

---

## ✅ **Conclusão sobre Funções Lambda em PHP**

Funções lambda em PHP, também conhecidas como **funções anônimas** ou **closures**, são uma ferramenta poderosa para criar funções pequenas e reutilizáveis **sem a necessidade de nomeá-las**. Elas são particularmente úteis quando você precisa de **funções temporárias** para **processar dados**, como em callbacks, mapeamento de arrays, e manipulação de coleções.

### Pontos principais:

- **Funções anônimas**: Não precisam de nome, podendo ser atribuídas a variáveis ou passadas como argumentos.
    
- **`use()`**: Permite que funções lambda capturem variáveis do **escopo externo**.
    
- **Funções de ordem superior**: Lambdas são ótimas para serem usadas como argumentos em funções como `array_map()`, `array_filter()`, `array_reduce()` e outras.
    

