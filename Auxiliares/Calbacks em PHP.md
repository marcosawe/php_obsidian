Em **[[PHP]]**, um **callback** é uma maneira de passar uma **função como argumento** para outra função. Isso permite que você escreva código mais flexível e reutilizável, especialmente útil em situações como processamento de arrays, manipulação de eventos, e chamadas assíncronas (em contextos como ReactPHP ou APIs).

---

## 📌 O que é um Callback?

Um **callback** em PHP pode ser:

1. **Nome de função (string)** – `'nomeDaFuncao'`
    
2. **Função anônima (Closure)** – `function() { ... }`
    
3. **Método de classe (array ou string com "::")** – `['Classe', 'metodo']` ou `'Classe::metodo'`
    

---

## ✅ Exemplos práticos de callbacks

### 1. **Callback como string (função global)**

```php
function digaOla($nome) {
    return "Olá, $nome!";
}

echo call_user_func('digaOla', 'Maria');
// Saída: Olá, Maria!
```

---

### 2. **Callback como Closure (função anônima)**

```php
$callback = function($nome) {
    return "Olá, $nome!";
};

echo $callback('João');
```

---

### 3. **Callback com método estático**

```php
class Saudacao {
    public static function ola($nome) {
        return "Olá, $nome!";
    }
}

echo call_user_func(['Saudacao', 'ola'], 'Lucas');
```

---

### 4. **Callback com método de instância**

```php
class Pessoa {
    public function saudacao($nome) {
        return "Oi, $nome!";
    }
}

$pessoa = new Pessoa();
echo call_user_func([$pessoa, 'saudacao'], 'Ana');
```

---

## 🔁 Callback em funções como `array_map()`, `array_filter()`, `usort()`

### `array_map` com função anônima:

```php
$nomes = ['joao', 'maria', 'ana'];
$maiusculas = array_map(function($nome) {
    return strtoupper($nome);
}, $nomes);

print_r($maiusculas);
// Saída: ['JOAO', 'MARIA', 'ANA']
```

### `usort` com callback para ordenação:

```php
$numeros = [3, 1, 4, 2];
usort($numeros, function($a, $b) {
    return $a - $b;
});

print_r($numeros); // [1, 2, 3, 4]
```

---

## 🔒 Segurança com callbacks

Evite usar `call_user_func()` ou `eval()` com dados do usuário sem validação — isso pode abrir portas para **execução de código malicioso**. Prefira `is_callable()` para validar um callback:

```php
if (is_callable($callback)) {
    call_user_func($callback, $param);
}
```

---

## 📚 Funções úteis relacionadas a callbacks

|Função|Descrição|
|---|---|
|`call_user_func()`|Chama um callback com argumentos.|
|`call_user_func_array()`|Chama um callback com um array de argumentos.|
|`is_callable()`|Verifica se a variável pode ser chamada como função.|
|`array_map()`|Aplica um callback a cada item de um array.|
|`array_filter()`|Filtra itens de um array com base em um callback.|
|`usort()`|Ordena um array com um callback de comparação.|

---

Se quiser, posso te mostrar um exemplo completo de como usar callbacks para criar um sistema de eventos, middlewares ou pipelines. Deseja um exemplo mais avançado?