# 🔄 Tipos de Dados Mutáveis em [[PHP]]

Em PHP, uma variável é considerada **mutável** quando seu conteúdo **pode ser alterado após a atribuição inicial**. Por padrão, **quase todos os tipos de dados em PHP são mutáveis**, especialmente arrays e objetos.

---

## 🔹 1. Variáveis Mutáveis

Em PHP, todas as variáveis são criadas dinamicamente e podem ter seus valores modificados livremente:

```php
$numero = 10;
$numero = 20; // Mutável — valor substituído

$texto = "Olá";
$texto = "Mundo"; // Mutável — tipo string continua válido
```

### 🧠 Reatribuição de Tipo

PHP permite que o **tipo da variável mude dinamicamente**:

```php
$valor = 100;
$valor = "Agora sou uma string"; // Permitido — PHP é fracamente tipado
```

> Se estiver usando `declare(strict_types=1);`, o comportamento pode ser limitado em funções com tipagem explícita.

---

## 📦 2. Arrays Mutáveis

Os arrays são **uma das estruturas mais flexíveis e mutáveis do PHP**. Você pode adicionar, remover, ou alterar elementos a qualquer momento.

```php
$numeros = [1, 2, 3];
$numeros[] = 4;         // Adiciona no final
$numeros[0] = 99;       // Modifica o primeiro elemento

print_r($numeros);      // [99, 2, 3, 4]
```

### 📌 Remoção de elementos

```php
unset($numeros[2]);     // Remove o índice 2
```

### 🔄 Reindexar

```php
$reindexado = array_values($numeros);
```

---

## 🔑 3. Dicionários Mutáveis (Arrays Associativos)

PHP não tem `Dictionary` como tipo separado — usamos arrays associativos para isso:

```php
$idades = [
    "Ana" => 25,
    "Carlos" => 30
];

$idades["Ana"] = 26;     // Modifica
$idades["Lucas"] = 22;   // Adiciona novo par

print_r($idades);
```

### 🔎 Verificações úteis:

```php
isset($idades["Carlos"]);    // true
array_key_exists("Lucas", $idades); // true
```

---

## 🔁 4. Objetos Mutáveis

**Objetos em PHP são mutáveis por padrão e manipulados por referência.**

```php
class Produto {
    public string $nome;
    public float $preco;
}

$p = new Produto();
$p->nome = "Caneta";
$p->preco = 5.90;

$p->preco = 6.50; // Mutável — a propriedade foi alterada
```

### 📍 Objetos por referência

```php
$a = new stdClass();
$b = $a;

$b->valor = 123;

var_dump($a); // $a também tem valor = 123
```

---

## 📚 5. Objetos Imutáveis com `readonly` (PHP 8.1+)

Você pode criar objetos **imutáveis** definindo propriedades como `readonly`:

```php
class Usuario {
    public readonly string $cpf;

    public function __construct(string $cpf) {
        $this->cpf = $cpf;
    }
}

$u = new Usuario("123.456.789-00");
// $u->cpf = "999.999.999-99"; // Erro! Propriedade readonly
```

---

## 🧾 6. Arrays com Tamanho Fixo

Embora **arrays em PHP não tenham tamanho fixo**, você pode simular imutabilidade ou fixar tamanho com validações manuais:

```php
$limite = [1, 2, 3];

if (count($limite) < 3) {
    $limite[] = 4; // Condicional
}
```

Ou usando objetos do tipo SPL:

```php
$array = new SplFixedArray(3);
$array[0] = 10;
$array[1] = 20;
```

---

## 🔧 Funções úteis para trabalhar com variáveis mutáveis

|Função|Descrição|
|---|---|
|`is_array($x)`|Verifica se é um array|
|`array_push($arr, $v)`|Adiciona elemento ao final|
|`unset($arr[$key])`|Remove elemento|
|`array_keys($arr)`|Retorna as chaves|
|`array_values($arr)`|Retorna os valores|
|`get_object_vars($obj)`|Retorna propriedades públicas de objeto|
|`property_exists($obj, 'x')`|Verifica se a propriedade existe|
|`clone $obj`|Clona um objeto (novo ponteiro)|

---

## ✅ Conclusão

|Estrutura|Mutável?|Observações|
|---|---|---|
|`int`, `float`|✅|Simplesmente reatribuível|
|`string`|✅|Pode ser substituída por outra|
|`array`|✅|Altamente mutável, versátil|
|`object`|✅|Por referência; cuidado com side effects|
|`readonly`|❌|Imutável após definição|
|`SplFixedArray`|✅🔒|Mutável, mas com tamanho fixo|

PHP oferece **alto nível de mutabilidade por padrão**, o que facilita prototipação e manipulação dinâmica de dados, mas exige **disciplina com validações, testes e encapsulamento** em sistemas maiores.