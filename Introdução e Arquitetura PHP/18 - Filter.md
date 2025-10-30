# 🧩 **Tudo sobre `filter` em [[PHP]]**

---

## 1. **Usando `array_filter()` em PHP**

A função **`array_filter()`** é usada para **filtrar os elementos de um array** com base em uma função de **callback**. Ela **retorna um novo array** com os valores que passaram no teste.

### 📚 Sintaxe:

```php
array_filter(array $array, callable $callback = null, int $mode = 0)
```

- **$array**: O array a ser filtrado.
    
- **$callback**: A função de callback usada para filtrar os valores.
    
- **$mode**: Opcional. Controla o comportamento do filtro (normalmente é `0` ou `ARRAY_FILTER_USE_KEY`).
    

---

### Exemplo Básico com `array_filter()`

Neste exemplo, vamos filtrar **valores maiores que 2** em um array numérico.

```php
<?php
$numeros = [1, 2, 3, 4, 5, 6];

$resultado = array_filter($numeros, function($n) {
    return $n > 2;
});

print_r($resultado);  // Saída: [3, 4, 5, 6]
?>
```

### Explicação:

- O **callback** (função anônima) verifica se cada valor é maior que 2.
    
- O **resultado** será um novo array, contendo apenas os valores que passaram no teste (maiores que 2).
    

---

## 2. **Usando `array_filter()` com uma função nomeada**

Você também pode usar uma **função nomeada** em vez de uma função anônima (closure).

### Exemplo com função nomeada:

```php
<?php
function maiorQue2($valor) {
    return $valor > 2;
}

$numeros = [1, 2, 3, 4, 5, 6];
$resultado = array_filter($numeros, "maiorQue2");

print_r($resultado);  // Saída: [3, 4, 5, 6]
?>
```

---

## 3. **Usando o `mode` para filtrar com base em chaves**

O parâmetro **`$mode`** permite que você controle se deseja filtrar **valores** ou **chaves**. Usando o valor `ARRAY_FILTER_USE_KEY`, você pode filtrar com base nas **chaves**.

### Exemplo com `ARRAY_FILTER_USE_KEY`:

```php
<?php
$dados = [
    1 => "Ana",
    2 => "Carlos",
    3 => "Maria",
    4 => "João"
];

$resultado = array_filter($dados, function($chave) {
    return $chave % 2 == 0;  // Filtra chaves pares
}, ARRAY_FILTER_USE_KEY);

print_r($resultado);  // Saída: [2 => "Carlos", 4 => "João"]
?>
```

---

## 4. **Filtrando arrays de objetos com `array_filter()`**

Você também pode filtrar **arrays de objetos** usando `array_filter()`. Aqui está um exemplo onde filtramos objetos de uma lista de **pessoas** que têm idade maior que 21.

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
}

$pessoas = [
    new Pessoa("Ana", 20),
    new Pessoa("Carlos", 25),
    new Pessoa("Maria", 22)
];

$resultado = array_filter($pessoas, function($pessoa) {
    return $pessoa->idade > 21;
});

foreach ($resultado as $pessoa) {
    echo $pessoa->nome . " tem " . $pessoa->idade . " anos.<br>";
}
// Saída:
// Carlos tem 25 anos.
// Maria tem 22 anos.
?>
```

---

## 5. **Funções de Filtro de Dados de Entrada em PHP**

PHP também possui **filtros específicos para dados de entrada**, como **validação e sanitização** de dados de formulários, utilizando as funções `filter_var()`, `filter_input()`, `filter_var_array()` e outras.

Essas funções são úteis para **validar**, **sanitizar** e **filtrar** dados antes de usá-los (por exemplo, ao coletar dados de um formulário ou de URLs).

### `filter_var()`

A função `filter_var()` é usada para **validar e sanitizar** um único valor de forma eficiente.

#### Sintaxe:

```php
filter_var(mixed $variable, int $filter, mixed $options = null)
```

- **$variable**: O valor a ser filtrado.
    
- **$filter**: O filtro que você deseja aplicar (por exemplo, `FILTER_VALIDATE_EMAIL`).
    
- **$options**: Opções adicionais, se necessário (por exemplo, para configurar regras de validação).
    

### Exemplo de `filter_var()`:

#### Validando um e-mail:

```php
<?php
$email = "usuario@dominio.com";

if (filter_var($email, FILTER_VALIDATE_EMAIL)) {
    echo "O e-mail é válido.";
} else {
    echo "O e-mail não é válido.";
}
// Saída: O e-mail é válido.
?>
```

#### Sanitizando uma URL:

```php
<?php
$url = "http://exemplo.com?name=José";

$limpa_url = filter_var($url, FILTER_SANITIZE_URL);
echo $limpa_url;  // Saída: http://exemplo.com?name=José
?>
```

---

## 6. **Funções de Filtro Avançadas**

### `filter_input()`

Esta função é usada para obter dados de **inputs externos** (como formulários ou URLs) de forma **segura**.

#### Sintaxe:

```php
filter_input(int $type, string $variable_name, int $filter = FILTER_DEFAULT, mixed $options = null)
```

- **$type**: O tipo de entrada (como `INPUT_GET`, `INPUT_POST`, etc.).
    
- **$variable_name**: O nome da variável (por exemplo, o nome de um campo de formulário).
    
- **$filter**: O filtro a ser aplicado (como `FILTER_SANITIZE_STRING`).
    
- **$options**: Opções adicionais para o filtro.
    

#### Exemplo de uso com `filter_input()`:

```php
<?php
// Supondo que um formulário tenha um campo 'email'
$email = filter_input(INPUT_POST, "email", FILTER_VALIDATE_EMAIL);

if ($email) {
    echo "E-mail válido: " . $email;
} else {
    echo "E-mail inválido.";
}
?>
```

---

## 7. **`filter_var_array()`**

Esta função é útil quando você tem **vários dados** para filtrar de uma vez, como quando você precisa validar vários campos de um formulário.

#### Sintaxe:

```php
filter_var_array(array $data, array $filters)
```

- **$data**: O array de dados a ser filtrado.
    
- **$filters**: O array de filtros que serão aplicados aos dados.
    

#### Exemplo de uso com `filter_var_array()`:

```php
<?php
$dados = [
    "email" => "usuario@dominio.com",
    "idade" => "25",
    "url" => "http://exemplo.com"
];

$regras = [
    "email" => FILTER_VALIDATE_EMAIL,
    "idade" => FILTER_VALIDATE_INT,
    "url" => FILTER_SANITIZE_URL
];

$resultado = filter_var_array($dados, $regras);

print_r($resultado);
?>
```

### Saída:

```php
Array
(
    [email] => usuario@dominio.com
    [idade] => 25
    [url] => http://exemplo.com
)
```

---

## ✅ **Conclusão sobre o uso de filtros em PHP**

- **`array_filter()`** é uma ferramenta poderosa para **filtrar** arrays com base em uma função de callback.
    
- **Filtros de entrada** como **`filter_var()`**, **`filter_input()`**, e **`filter_var_array()`** são fundamentais para **validar** e **sanitizar dados** provenientes de fontes externas (ex: formulários, URLs).
    
- Usar filtros **aumenta a segurança e a confiabilidade do seu código**, especialmente ao lidar com dados de usuários.
    

Com essas ferramentas, você tem um controle excelente sobre os dados que entram no seu sistema, tornando seu código mais seguro e eficiente.

---
