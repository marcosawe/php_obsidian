# 🛡️ Segurança em Relação a Valores Nulos em [[PHP]]

Em PHP, trabalhar corretamente com **valores nulos (`null`)** é essencial para evitar **erros de lógica, avisos (`warnings`) e comportamento inesperado**. Embora PHP seja uma linguagem tolerante, o **tratamento seguro de nulidade é uma prática essencial**, especialmente em projetos de médio e grande porte.

---

## 🔹 1. O Que é `null` em PHP?

`null` é um tipo especial que representa **ausência de valor**. Uma variável é considerada nula quando:

- É explicitamente atribuída como `null`
- Ainda **não foi inicializada**
- Foi **destruída** com `unset()`

```php
$variavel = null;
```

---

## ✅ 2. Verificando Nulidade com `if`

Antes de acessar valores que **podem ser nulos**, é recomendável fazer uma verificação:

```php
$nome = null;

if ($nome !== null) {
    echo strlen($nome);
}
```

> Usar `!==` é mais seguro do que `!=`, pois impede coerções de tipo.

---

## 🧪 3. Operador de Coalescência Nula (`??`)

O operador `??` permite retornar um valor **padrão** se a variável for **nula ou indefinida**.

```php
$nome = null;
$mensagem = $nome ?? "Nome não informado";
echo $mensagem; // Saída: Nome não informado
```

> Esse operador é seguro, não lança erro se a variável ainda **não existir**.

---

## 🔁 4. Operador de Atribuição Nula (`??=`) — PHP 7.4+

Atribui um valor **somente se** a variável **ainda não estiver definida ou for nula**:

```php
$nome ??= "Desconhecido";
echo $nome;
```

---

## 🔍 5. Operador de Acesso Seguro (`?->`) — PHP 8.0+

Em objetos, o operador `?->` permite acessar propriedades/métodos sem lançar erro se o objeto for `null`.

```php
class Usuario {
    public ?string $nome = null;
}

$usuario = null;

echo $usuario?->nome; // Não lança erro — retorna null
```

> Esse recurso é essencial em aplicações orientadas a objetos.

---

## 🧱 6. Tipos de Propriedade Nula com `?tipo`

Desde o PHP 7.4+, é possível declarar propriedades ou parâmetros que aceitam `null` com prefixo `?`.

```php
function exibir(?string $mensagem) {
    echo $mensagem ?? "Nada informado";
}
```

> A tipagem `?string` indica: aceita `string` **ou** `null`.

---

## 🧹 7. Funções Úteis para Trabalhar com Nulos

|Função|Finalidade|
|---|---|
|`isset($var)`|Verifica se existe e **não é null**|
|`empty($var)`|Verifica se está vazia (`null`, `0`, `''`, etc.)|
|`is_null($var)`|Retorna `true` se a variável for exatamente `null`|
|`unset($var)`|Remove a variável (passa a ser `null`)|

### Exemplos:

```php
$var = null;

isset($var);     // false
empty($var);     // true
is_null($var);   // true
```

---

## ⚠️ 8. Cuidados ao Acessar Valores Nulos

```php
$nome = null;
// echo strlen($nome); // Warning: strlen() expects parameter 1 to be string
```

✅ Solução segura:

```php
echo strlen($nome ?? ""); // strlen("") => 0
```

---

## ❌ 9. Null como Referência Inválida

Atenção ao usar objetos ou métodos com variáveis potencialmente nulas:

```php
$cliente = null;
// $cliente->nome; // Fatal error em versões < 8.0

// Correto (PHP 8.0+)
echo $cliente?->nome ?? "Sem nome";
```

---

## 🧠 10. Estratégias para Segurança e Boas Práticas

|Estratégia|Descrição|
|---|---|
|Tipagem de parâmetros com `?tipo`|Clarifica que valores podem ser nulos|
|Uso de `??` e `??=`|Define padrões de forma segura|
|Operador de acesso seguro `?->`|Evita erros de acesso em objetos|
|Validação com `isset()` / `is_null()`|Previne avisos e exceções silenciosas|
|Documentação via PHPDoc|Indica claramente onde nulos são esperados|

---

## ✅ Conclusão

PHP fornece uma gama poderosa de recursos para **detectar, prevenir e tratar valores nulos de forma segura**, como:

- `??` e `??=` para fallback seguro
- Tipagem nula com `?tipo`
- Acesso condicional com `?->`
- Validação explícita com `isset()`, `is_null()`

Aplicando essas técnicas, você evita erros como **"trying to access property of non-object"**, **avisos desnecessários**, e torna seu código **mais robusto e à prova de falhas**.