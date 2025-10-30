# 🧩 **Tudo sobre Arrays em [[PHP]] – Guia Definitivo**

---

## 🧱 **1. O que é um array em PHP?**

Um array é uma **estrutura de dados que armazena múltiplos valores em uma única variável**. Em PHP, arrays podem ser:

- **Indexados** (chaves numéricas)
    
- **Associativos** (chaves nomeadas)
    
- **Multidimensionais** (arrays dentro de arrays)
    

---

## 🧰 **2. Como declarar arrays**

### 🔹 [[Array indexado]]

```php
$frutas = ["maçã", "banana", "laranja"];
```

### 🔹 [[Array associativo]]

```php
$pessoa = [
    "nome" => "João",
    "idade" => 30
];
```

### 🔹 [[Array multidimensional]]

```php
$turma = [
    ["nome" => "Ana", "idade" => 20],
    ["nome" => "Bruno", "idade" => 22]
];
```

---

## 🔄 **3. Iterando arrays**

### `foreach`

```php
foreach ($frutas as $fruta) {
    echo $fruta . "<br>";
}

foreach ($pessoa as $chave => $valor) {
    echo "$chave: $valor<br>";
}
```

### `for` (em arrays indexados)

```php
for ($i = 0; $i < count($frutas); $i++) {
    echo $frutas[$i];
}
```

---

## 🧮 **4. Funções essenciais para arrays**

### 🔍 Verificação

| Função                            | Descrição                         |
| --------------------------------- | --------------------------------- |
| `isset($array['x'])`              | Verifica se existe                |
| `in_array(valor, $array)`         | Verifica se o valor está no array |
| `array_key_exists(chave, $array)` | Verifica chave específica         |

### 📏 Tamanho

```php
count($array); // Número de elementos
sizeof($array); // Igual ao count()
```

---

## 🛠️ **5. Manipulação de arrays**

### 📥 Adicionar elementos

```php
$frutas[] = "uva"; // adiciona ao final
array_push($frutas, "manga"); // adiciona ao final
```

### ❌ Remover elementos

```php
array_pop($frutas);     // remove o último
array_shift($frutas);   // remove o primeiro
unset($frutas[1]);      // remove um índice específico
```

### 🧩 Inserir no início

```php
array_unshift($frutas, "morango");
```

---

## 🔁 **6. Ordenação de arrays**

### Simples

```php
sort($frutas);        // ordem crescente
rsort($frutas);       // ordem decrescente
```

### Associativo (por valor ou chave)

```php
asort($pessoa);       // por valor
ksort($pessoa);       // por chave
arsort($pessoa);      // valor decrescente
krsort($pessoa);      // chave decrescente
```

---

## 🧬 **7. Funções avançadas de arrays**

|Função|Descrição|
|---|---|
|`array_merge()`|Junta dois ou mais arrays|
|`array_diff()`|Diferença entre arrays|
|`array_intersect()`|Interseção de arrays|
|`array_unique()`|Remove valores duplicados|
|`array_reverse()`|Inverte a ordem dos elementos|
|`array_slice()`|Retorna parte de um array|
|`array_splice()`|Remove ou substitui parte de um array|
|`array_map()`|Aplica uma função a cada elemento do array|
|`array_filter()`|Filtra elementos com base em uma função|
|`array_reduce()`|Reduz o array a um único valor|
|`array_keys()`|Retorna todas as chaves|
|`array_values()`|Retorna todos os valores|
|`array_combine()`|Cria um array com chaves e valores separados|
|`range(início, fim)`|Cria um array com uma sequência|

---

## 📐 **8. Arrays Multidimensionais**

```php
$alunos = [
    ["nome" => "Ana", "notas" => [7, 8, 9]],
    ["nome" => "Carlos", "notas" => [6, 7, 8]]
];

foreach ($alunos as $aluno) {
    echo $aluno["nome"] . ": " . array_sum($aluno["notas"]) / 3 . "<br>";
}
```

---

## 🧠 **9. Array Destructuring (PHP 7+)**

```php
$coordenadas = [10, 20];
[$x, $y] = $coordenadas;
echo "X = $x, Y = $y";
```

---

## 📦 **10. Conversão entre array e string**

### `implode()` – array para string

```php
$lista = ["a", "b", "c"];
echo implode("-", $lista); // a-b-c
```

### `explode()` – string para array

```php
$str = "laranja,maçã,banana";
$frutas = explode(",", $str);
```

---

## 🧪 **11. Verificando tipo**

```php
is_array($dados); // true ou false
```

---

## 🚫 **12. Arrays associativos e ordenação**

PHP **mantém a ordem de inserção** em arrays associativos (PHP 7.0+), mas algumas funções de ordenação **reindexam** os arrays (ex: `sort()`).

---

## ✅ **13. Boas práticas**

- Use `foreach` sempre que possível
    
- Cuidado com `sort()` – ela **remove as chaves**
    
- Use `array_filter()` e `array_map()` para lógica limpa e funcional
    
- Prefira `isset()` a `array_key_exists()` por desempenho
    
- Combine `count()` com `empty()` para testes rápidos
    

---
