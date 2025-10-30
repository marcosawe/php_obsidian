# 🧩 **Tudo sobre Arrays Multidimensionais em [[PHP]]**

---

## 🔍 **O que são Arrays Multidimensionais?**

Arrays multidimensionais são **arrays que contêm outros arrays** como elementos. Isso cria uma estrutura de dados em que você pode acessar **dados aninhados** de forma muito organizada.

### Exemplo básico:

```php
$alunos = [
    ["nome" => "Ana", "idade" => 20, "cidade" => "São Paulo"],
    ["nome" => "Carlos", "idade" => 22, "cidade" => "Curitiba"],
    ["nome" => "Maria", "idade" => 21, "cidade" => "Rio de Janeiro"]
];
```

Nesse exemplo, temos um array multidimensional com **3 elementos** (um para cada aluno). Cada elemento é um **array associativo** que contém os dados de cada aluno.

---

## 🧰 **Como Declarar um Array Multidimensional**

Você pode criar um array multidimensional de várias maneiras. A forma mais comum é usar colchetes `[]` para definir cada nível do array.

### Exemplo de um **array multidimensional simples**:

```php
$alunos = [
    ["nome" => "Ana", "idade" => 20, "cidade" => "São Paulo"],
    ["nome" => "Carlos", "idade" => 22, "cidade" => "Curitiba"]
];
```

Neste exemplo, temos um array de **2 alunos**. Cada aluno é representado como um **array associativo** contendo chaves e valores.

---

## ⚡ **Acessando Elementos em Arrays Multidimensionais**

Para acessar os **valores internos** de um array multidimensional, você utiliza **índices e chaves**.

### Exemplo:

```php
$alunos = [
    ["nome" => "Ana", "idade" => 20, "cidade" => "São Paulo"],
    ["nome" => "Carlos", "idade" => 22, "cidade" => "Curitiba"]
];

// Acessando o nome do primeiro aluno
echo $alunos[0]["nome"];  // Saída: Ana

// Acessando a idade do segundo aluno
echo $alunos[1]["idade"]; // Saída: 22
```

### Explicação:

- `[$alunos[0]["nome"]]` — Acessa o primeiro aluno (índice 0) e, dentro dele, acessa o valor da chave `"nome"`.
    
- `[$alunos[1]["idade"]]` — Acessa o segundo aluno (índice 1) e, dentro dele, acessa o valor da chave `"idade"`.
    

---

## 🔄 **Manipulação de Arrays Multidimensionais**

### 1. **Adicionar elementos**

Adicionar um novo **aluno** ao array multidimensional:

```php
$alunos[] = ["nome" => "João", "idade" => 23, "cidade" => "Porto Alegre"];
```

Agora, o array `$alunos` terá 3 elementos.

### 2. **Remover elementos**

Você pode **remover um aluno específico** (ou qualquer outro valor) com a função `unset()`:

```php
unset($alunos[1]);  // Remove o segundo aluno (Carlos)
```

### 3. **Alterar elementos**

Você pode **modificar** os dados dentro de um array multidimensional, acessando as posições e as chaves:

```php
$alunos[0]["idade"] = 21;  // Alterar a idade de Ana para 21
```

---

## 🧑‍💻 **Iterando Arrays Multidimensionais**

A maneira mais comum de **iterar** em um array multidimensional é usando o **`foreach`**, que permite percorrer tanto as **chaves** quanto os **valores**.

### Exemplo de iteração simples:

```php
$alunos = [
    ["nome" => "Ana", "idade" => 20, "cidade" => "São Paulo"],
    ["nome" => "Carlos", "idade" => 22, "cidade" => "Curitiba"]
];

foreach ($alunos as $aluno) {
    echo "Nome: " . $aluno["nome"] . "<br>";
    echo "Idade: " . $aluno["idade"] . "<br>";
    echo "Cidade: " . $aluno["cidade"] . "<br><br>";
}
```

### Explicação:

- A variável `$aluno` em cada iteração representa um **array associativo**.
    
- A chave `"nome"`, `"idade"` e `"cidade"` são acessadas diretamente dentro de cada elemento do array.
    

### Iterando com índices e valores:

```php
foreach ($alunos as $indice => $aluno) {
    echo "Aluno $indice: " . $aluno["nome"] . "<br>";
}
```

Agora, você também pode acessar o **índice** de cada aluno no array multidimensional.

---

## 🧠 **Funções Comuns com Arrays Multidimensionais**

Aqui estão algumas funções úteis que você pode usar para manipular arrays multidimensionais:

|Função|Descrição|
|---|---|
|`array_map()`|Aplica uma função a todos os elementos de um array|
|`array_filter()`|Filtra os elementos de um array com base em uma função|
|`array_merge()`|Junta dois ou mais arrays multidimensionais|
|`array_column()`|Retorna uma coluna de um array multidimensional|
|`array_slice()`|Retorna uma parte do array multidimensional|
|`array_reduce()`|Reduz o array a um único valor usando uma função|
|`array_walk()`|Aplica uma função de modificação aos elementos do array|

---

## 📊 **Exemplo de `array_column()`**

Se você tem um array multidimensional e quer obter uma **coluna específica** (por exemplo, uma lista de nomes), pode usar a função `array_column()`.

```php
$alunos = [
    ["nome" => "Ana", "idade" => 20, "cidade" => "São Paulo"],
    ["nome" => "Carlos", "idade" => 22, "cidade" => "Curitiba"]
];

$nomes = array_column($alunos, "nome");
print_r($nomes); // Saída: ["Ana", "Carlos"]
```

---

## 🧩 **Exemplo Completo de Array Multidimensional**

Aqui está um exemplo completo de como criar, modificar e iterar um **array multidimensional**:

```php
<?php
$alunos = [
    ["nome" => "Ana", "idade" => 20, "cidade" => "São Paulo"],
    ["nome" => "Carlos", "idade" => 22, "cidade" => "Curitiba"]
];

// Adicionando um novo aluno
$alunos[] = ["nome" => "Maria", "idade" => 21, "cidade" => "Rio de Janeiro"];

// Alterando a idade do primeiro aluno
$alunos[0]["idade"] = 21;

// Removendo o segundo aluno
unset($alunos[1]);

// Iterando e exibindo os dados
foreach ($alunos as $aluno) {
    echo "Nome: " . $aluno["nome"] . "<br>";
    echo "Idade: " . $aluno["idade"] . "<br>";
    echo "Cidade: " . $aluno["cidade"] . "<br><br>";
}
?>
```

---

## ✅ **Conclusão sobre Arrays Multidimensionais em PHP**

Arrays multidimensionais em PHP são uma **ferramenta poderosa** para organizar dados estruturados, como **listas de objetos**, **matrizes** e **tabelas de dados**. Eles permitem que você armazene **dados complexos** de maneira organizada, onde você pode acessar facilmente **valores dentro de valores**.

Com funções nativas poderosas como `array_map()`, `array_column()`, e `array_merge()`, você tem um grande controle sobre seus dados, seja para modificar, filtrar ou manipular.

---
