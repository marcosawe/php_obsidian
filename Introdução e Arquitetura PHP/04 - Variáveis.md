# 🧠 **Guia Técnico Completo: Variáveis, Tipos de Dados e Constantes em [[PHP]]**

---

## 📌 O que são Variáveis?

Em PHP, variáveis são elementos que armazenam dados temporariamente na memória. Toda variável **deve começar com o símbolo `$`**, seguido por um nome que **diferencia maiúsculas de minúsculas** (`$valor` ≠ `$Valor`).

```php
$nome = "João";
$idade = 30;
```

PHP é uma linguagem de **tipagem dinâmica**, mas oferece suporte à **tipagem estática opcional** desde o PHP 7. A partir do PHP 8, isso se tornou ainda mais robusto com `union types`, `readonly`, e `mixed`.

---

## 🧬 Tipos de Dados — Estrutura e Tabela Completa

PHP possui um conjunto de **tipos primitivos e compostos**, cada um com características distintas:

### 📊 Tabela de Tipos e Ranges

|Tipo|Tamanho (bits)*|Valor Mínimo|Valor Máximo|Observações Técnicas|
|---|---|---|---|---|
|**int**|32 ou 64 bits|-2^31 a 2^31-1 (32 bits)-2^63 a 2^63-1 (64 bits)|Depende da arquitetura (use `PHP_INT_MAX`)|Inteiros assinados; converte para float se necessário|
|**float**|64 bits (double)|~±1.7E-308|~±1.8E+308|IEEE 754; cuidado com precisão|
|**string**|Variável|—|—|Sequência de bytes; imutável|
|**bool**|1 bit (lógico)|`false`|`true`|Aceita coerção de vários tipos|
|**array**|Dinâmico|—|—|Pode ser indexado, associativo ou misto|
|**object**|Dinâmico|—|—|Instância de classe, mutável por referência|
|**null**|0 bits|`null`|`null`|Valor ausente ou resetado|
|**resource**|Interno|`Resource id #x`|—|Arquivos, conexões, etc|
|**callable**|—|—|—|Funções/métodos invocáveis|
|**mixed**|—|—|—|(PHP 8.0+) Aceita qualquer tipo|
|**never**|—|—|—|(PHP 8.1+) Funções que nunca retornam|
|**void**|—|—|—|Indica ausência de retorno|
|**iterable**|—|—|—|(PHP 7.1+) Arrays ou objetos que implementam `Traversable`|

> Use `PHP_INT_SIZE` e `PHP_INT_MAX` para identificar o range real do tipo `int` no sistema atual.

---

## 🔒 Constantes e Imutabilidade

### `const` (em escopo global ou classe)

```php
const PI = 3.1415;
```

### `define()` (modo clássico)

```php
define("APP_NAME", "MeuSistema");
```

### `readonly` (a partir do PHP 8.1)

```php
class Usuario {
    public readonly int $id;

    public function __construct(int $id) {
        $this->id = $id; // Só pode ser definido uma vez
    }
}
```

> Constantes são globais por natureza. `readonly` é usado para propriedades imutáveis em instâncias de classe.

---

## ⚙️ Funções Auxiliares para Variáveis

### 🔍 Verificação de tipo

|Função|Retorno|
|---|---|
|`is_int($x)`|`true` se for inteiro|
|`is_float($x)`|`true` se for float|
|`is_string($x)`|`true` se for string|
|`is_bool($x)`|`true` se for booleano|
|`is_array($x)`|`true` se for array|
|`is_object($x)`|`true` se for objeto|
|`is_null($x)`|`true` se for null|

### 🔁 Conversão de tipo (casting)

```php
$valor = "123";

(int) $valor;       // 123
(float) $valor;     // 123.0
(bool) $valor;      // true
(string) $valor;    // "123"
```

> Cuidado com coercões implícitas. Use `declare(strict_types=1);` no topo do arquivo para exigir tipos exatos.

---

## 🧠 Inferência de Tipo e Tipagem Estática

PHP permite definir tipos em parâmetros, retornos e propriedades:

```php
declare(strict_types=1);

function somar(int $a, int $b): int {
    return $a + $b;
}
```

> Tipagem estática ajuda a evitar bugs e melhora a legibilidade e autocompletar em IDEs.

---

## 📥 Entrada e 📤 Saída de Variáveis (modo terminal)

### Entrada com `readline()` (modo CLI)

```php
$nome = readline("Digite seu nome: ");
echo "Olá, $nome!" . PHP_EOL;
```

### Saída com `echo`, `print`, `fwrite()`

```php
echo "Valor: $valor" . PHP_EOL;
print("Exemplo\n");
fwrite(STDOUT, "Saída direta\n");
```

---

## 🔄 Mutabilidade e Referência

### Referência entre variáveis

```php
$a = 10;
$b = &$a;
$b = 20;

echo $a; // 20
```

> Objetos são manipulados por referência por padrão.

---

## 🧪 Utilitários Especiais

### Verificar tipo com `gettype()`

```php
echo gettype(123); // "integer"
```

### ID interno de objeto

```php
$obj = new stdClass();
echo spl_object_id($obj);
```

### Dump de variável para debug

```php
var_dump($variavel);
print_r($array);
```

### Função para verificar existência de variável

```php
isset($variavel);     // true se definida e não for null
empty($variavel);     // true se estiver "vazia" (0, "", null, false, etc)
```

---

## ✅ Boas Práticas

- Use nomes de variáveis **claros e descritivos** (`$precoTotal`, `$usuarioAtivo`)
- Utilize `const` e `readonly` sempre que possível
- Evite reatribuir tipos a uma mesma variável
- Tipagem explícita melhora legibilidade e segurança
- Valide todas entradas externas (`filter_var`, `ctype_*`, `is_*`)
- Documente tipos em comentários ou com PHPDoc

---

Se quiser, posso complementar com:

- Tipos compostos (`int|string`, `?int`, `array<int, string>`)
- Padrões de imutabilidade com value objects
- Validação avançada com `assert()`, `filter_var()`, `symfony/validator`

Deseja que a gente siga para orientação a objetos, arrays, operadores ou lógica condicional agora?