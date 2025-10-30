Fico feliz que tenha gostado! Vamos então **completar o guia** com **todos os campos (parâmetros e opções) possíveis** ao usar os **filtros de validação em [[PHP]]** com `filter_input()`, `filter_var()` e `filter_input_array()`.

---

# 🧾 Todos os Campos e Opções Possíveis com `FILTER_VALIDATE_*`

---

## 📌 **Função Base**

```php
filter_input(
  int $type,
  string $variable_name,
  int $filter = FILTER_DEFAULT,
  array|int $options = 0
): mixed
```

---

## 🔍 **1. `$type` – Origem dos Dados**

|Constante|Equivalente|
|---|---|
|`INPUT_GET`|`$_GET`|
|`INPUT_POST`|`$_POST`|
|`INPUT_COOKIE`|`$_COOKIE`|
|`INPUT_SERVER`|`$_SERVER`|
|`INPUT_ENV`|`$_ENV`|

---

## 🔍 **2. `$filter` – Filtros de Validação**

|Filtro|O que valida|
|---|---|
|`FILTER_VALIDATE_BOOLEAN`|Se é booleano (`true/false`, `1/0`, `on/off`)|
|`FILTER_VALIDATE_EMAIL`|Formato de e-mail válido|
|`FILTER_VALIDATE_FLOAT`|Número decimal|
|`FILTER_VALIDATE_INT`|Número inteiro|
|`FILTER_VALIDATE_IP`|Endereço IP|
|`FILTER_VALIDATE_REGEXP`|Validação via regex|
|`FILTER_VALIDATE_URL`|Formato de URL|

---

## 🔧 **3. `$options` – Array com opções e flags**

```php
$options = [
  'options' => [ /* configurações do filtro */ ],
  'flags'   => FILTER_FLAG_*
];
```

---

### ✅ Para `FILTER_VALIDATE_INT` e `FILTER_VALIDATE_FLOAT`

```php
[
  'options' => [
    'min_range' => int,
    'max_range' => int,
    'default' => mixed
  ],
  'flags' => FILTER_FLAG_ALLOW_THOUSAND
]
```

|Opção|Descrição|
|---|---|
|`min_range`|Valor mínimo permitido|
|`max_range`|Valor máximo permitido|
|`default`|Valor padrão caso a validação falhe|

---

### ✅ Para `FILTER_VALIDATE_BOOLEAN`

```php
[
  'flags' => FILTER_NULL_ON_FAILURE
]
```

|Flag|Efeito|
|---|---|
|`FILTER_NULL_ON_FAILURE`|Retorna `null` se falhar (em vez de `false`)|

---

### ✅ Para `FILTER_VALIDATE_REGEXP`

```php
[
  'options' => [
    'regexp' => string (padrão da regex)
  ]
]
```

---

### ✅ Para `FILTER_VALIDATE_IP`

|Flag|Significado|
|---|---|
|`FILTER_FLAG_IPV4`|Valida apenas IPv4|
|`FILTER_FLAG_IPV6`|Valida apenas IPv6|
|`FILTER_FLAG_NO_PRIV_RANGE`|Exclui IPs privados (ex: 192.168.*)|
|`FILTER_FLAG_NO_RES_RANGE`|Exclui IPs reservados|

---

### ✅ Para `FILTER_VALIDATE_URL`

|Flag|Descrição|
|---|---|
|`FILTER_FLAG_PATH_REQUIRED`|A URL deve conter um caminho (`/exemplo`)|
|`FILTER_FLAG_QUERY_REQUIRED`|A URL deve conter uma query string (`?id=1`)|

---

## ✅ `filter_input_array()` – Vários de uma vez

```php
$campos = filter_input_array(INPUT_POST, [
  'email' => FILTER_VALIDATE_EMAIL,
  'idade' => [
    'filter' => FILTER_VALIDATE_INT,
    'options' => ['min_range' => 18, 'max_range' => 99],
    'flags' => FILTER_NULL_ON_FAILURE
  ],
  'ativo' => [
    'filter' => FILTER_VALIDATE_BOOLEAN,
    'flags'  => FILTER_NULL_ON_FAILURE
  ]
]);
```

---

## 🔐 **Resumo Visual das Opções por Filtro**

|Filtro|`options` disponíveis|`flags` disponíveis|
|---|---|---|
|`FILTER_VALIDATE_INT`|`min_range`, `max_range`, `default`|`FILTER_FLAG_ALLOW_THOUSAND`|
|`FILTER_VALIDATE_FLOAT`|`default`|`FILTER_FLAG_ALLOW_THOUSAND`, `FILTER_FLAG_ALLOW_SCIENTIFIC`|
|`FILTER_VALIDATE_EMAIL`|`default`|`FILTER_NULL_ON_FAILURE`|
|`FILTER_VALIDATE_BOOLEAN`|—|`FILTER_NULL_ON_FAILURE`|
|`FILTER_VALIDATE_IP`|—|`FILTER_FLAG_IPV4`, `FILTER_FLAG_IPV6`, `FILTER_FLAG_NO_PRIV_RANGE`, `FILTER_FLAG_NO_RES_RANGE`|
|`FILTER_VALIDATE_URL`|—|`FILTER_FLAG_PATH_REQUIRED`, `FILTER_FLAG_QUERY_REQUIRED`|
|`FILTER_VALIDATE_REGEXP`|`regexp`|—|

---

## 🏁 **Conclusão**

> Os campos disponíveis para `filter_input()` e os filtros de validação são altamente flexíveis e permitem:
> 
> - ✅ Validação segura e concisa
>     
> - ✅ Filtros com restrições personalizadas
>     
> - ✅ Tratamento de múltiplos campos com clareza e performance
>     

---

Se quiser, posso gerar:

- 📄 Um **PDF com tabela de todos os filtros, opções e exemplos**.
    
- 💻 Um **template PHP pronto com formulário e validações reais**.
    

Deseja que eu prepare algum desses para você? 🚀📥