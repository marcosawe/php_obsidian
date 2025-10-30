# 🔤 Criação e Manipulação de Strings em [[PHP]]

Em PHP, **strings são sequências de caracteres representadas por aspas simples ou duplas**. Elas são **imutáveis em operações diretas** (sem modificar a string original) e oferecem uma vasta gama de **funções nativas para manipulação textual eficiente e segura**.

---

## 🧱 1. Criando Strings

Strings podem ser criadas com aspas simples `'` ou duplas `"`:

```php
$saudacao = "Olá, Mundo!";
echo $saudacao;
```

> Aspas **duplas permitem interpolação** de variáveis; aspas simples não.

---

## ➕ 2. Concatenação de Strings

### Utilizando o operador `.` (ponto):

```php
$saudacao = "Olá" . " " . "Mundo!";
echo $saudacao;
```

### Concatenação com variável:

```php
$nome = "Maria";
echo "Olá, " . $nome . "!";
```

> Em PHP, o `.` é o operador oficial de concatenação.

---

## 💬 3. Interpolação de Strings (Aspas Duplas)

```php
$nome = "Carlos";
$mensagem = "Olá, $nome!";
echo $mensagem; // Olá, Carlos!
```

Usando chaves `{}` para clareza:

```php
echo "Bem-vindo, {$nome}!";
```

---

## 🔍 4. Acessando Caracteres e Substrings

### Acesso como array (string indexada):

```php
$texto = "PHP";
echo $texto[0]; // 'P'
echo $texto[1]; // 'H'
```

### Extraindo parte da string com `substr()`:

```php
$frase = "Hello, World!";
echo substr($frase, 7, 5); // "World"
echo substr($frase, 7);    // "World!"
```

> Índices negativos contam a partir do fim.

---

## 📝 5. Strings Multilinha

### Aspas duplas com `\n` (quebra de linha):

```php
$texto = "Linha 1\nLinha 2";
echo $texto;
```

### Heredoc (PHP 7+):

```php
$texto = <<<TEXTO
Esta é uma string
com múltiplas linhas.
TEXTO;

echo $texto;
```

### Nowdoc (sem interpolação):

```php
$raw = <<<'RAW'
Nada será interpretado aqui.
Nem variáveis como $isso.
RAW;
```

---

## 🧰 6. Funções Úteis de Manipulação de String

|Função|Descrição|
|---|---|
|`strlen()`|Retorna o comprimento da string|
|`strtoupper()`|Converte para maiúsculas|
|`strtolower()`|Converte para minúsculas|
|`trim()`|Remove espaços em branco|
|`ltrim()`, `rtrim()`|Remove espaços à esquerda/direita|
|`str_replace()`|Substitui substrings|
|`explode()`|Divide string em array (semelhante ao split)|
|`implode()` ou `join()`|Junta array em string|

### Exemplo prático:

```php
$frase = "   PHP é incrível!   ";
echo trim($frase);                         // Remove espaços
echo str_replace("incrível", "fantástico", $frase);
print_r(explode(" ", trim($frase)));      // Divide em array
echo implode("-", explode(" ", trim($frase))); // Junta com "-"
```

---

## 🧮 7. Expressões Regulares com `preg_*`

### Substituição com `preg_replace()`:

```php
$texto = "Hello, World!";
$resultado = preg_replace("/[aeiou]/i", "*", $texto);
echo $resultado; // "H*ll*, W*rld!"
```

### Validação com `preg_match()`:

```php
$email = "user@email.com";
if (preg_match("/^[\w\-\.]+@[\w\-]+\.\w+$/", $email)) {
    echo "Email válido!";
}
```

---

## 🌐 8. Trabalhando com Caracteres Unicode

### Strings com UTF-8:

PHP trata strings como bytes, então para UTF-8 use funções **multibyte-safe**:

```php
$emoji = "😊";

echo mb_strlen($emoji);               // 1
echo mb_substr($emoji, 0, 1);         // 😊
echo mb_convert_encoding($emoji, "UTF-8", "auto");
```

### Unicode code point:

```php
$char = "😊";
$code = unpack("N", mb_convert_encoding($char, "UCS-4BE", "UTF-8"));
echo "Unicode: U+" . strtoupper(dechex($code[1]));
```

---

## 🔐 9. Comparação Segura de Strings

Evite comparar diretamente com `==` ou `!=` para dados sensíveis:

```php
$password1 = "123456";
$password2 = "123456";

if (hash_equals($password1, $password2)) {
    echo "Iguais com segurança!";
}
```

> `hash_equals()` previne ataques de timing.

---

## 📌 10. Verificações e Utilidades Adicionais

|Função|Uso|
|---|---|
|`strpos($str, $sub)`|Retorna posição de substring|
|`str_contains()` (PHP 8)|Verifica se contém determinado texto|
|`str_starts_with()` (PHP 8)|Verifica prefixo|
|`str_ends_with()` (PHP 8)|Verifica sufixo|
|`sprintf()`|Formatação de string controlada|

### Exemplo com `sprintf()`:

```php
$preco = 45.9;
echo sprintf("Preço: R$ %.2f", $preco); // Preço: R$ 45.90
```

---

## ✅ Conclusão

PHP oferece um **arsenal poderoso de funções para manipulação de strings**, tanto para uso simples quanto para aplicações mais avançadas, como:

- **Concatenação e interpolação seguras**
- **Multilinhas e heredoc**
- **Expressões regulares**
- **Unicode e segurança**
- **Funções multibyte com `mb_*` para UTF-8**

# 📚 **Todos os Métodos de Strings em PHP**

[[Métodos de Strings em PHP]]