Excelente! Aqui está uma **lista abrangente, técnica e organizada de todos os principais métodos e funções nativas para manipulação de strings em PHP**, incluindo funções clássicas, multibyte (`mb_*`), regulares (`preg_*`) e modernas (PHP 8+), com suas descrições e exemplos de uso.

---

# 📚 **Todos os Métodos de Strings em PHP**

---

## 🔹 **1. Funções Básicas de Manipulação**

|Função|Descrição|
|---|---|
|`strlen($str)`|Retorna o comprimento da string (em bytes)|
|`trim($str)`|Remove espaços em branco do início e fim|
|`ltrim($str)`|Remove espaços à esquerda|
|`rtrim($str)`|Remove espaços à direita|
|`strtoupper($str)`|Converte para letras maiúsculas|
|`strtolower($str)`|Converte para letras minúsculas|
|`ucfirst($str)`|Converte a primeira letra para maiúscula|
|`lcfirst($str)`|Converte a primeira letra para minúscula|
|`ucwords($str)`|Converte a primeira letra de cada palavra em maiúscula|
|`strrev($str)`|Inverte os caracteres da string|
|`str_repeat($str, n)`|Repete a string `n` vezes|
|`str_replace($buscar, $substituir, $str)`|Substitui todas as ocorrências|
|`str_ireplace()`|Substitui ignorando maiúsculas/minúsculas|
|`substr($str, $inicio, $comprimento)`|Extrai parte da string|
|`chunk_split($str, $tamanho, $separador)`|Divide a string em blocos|

---

## 🔎 **2. Pesquisa e Análise**

|Função|Descrição|
|---|---|
|`strpos($str, $substr)`|Retorna a posição da primeira ocorrência|
|`stripos()`|Mesma coisa, mas case-insensitive|
|`strrpos()`|Última ocorrência (case-sensitive)|
|`strripos()`|Última ocorrência (case-insensitive)|
|`str_contains($str, $sub)`|**(PHP 8+)** Verifica se contém a substring|
|`str_starts_with()`|**(PHP 8+)** Verifica se começa com a substring|
|`str_ends_with()`|**(PHP 8+)** Verifica se termina com a substring|
|`substr_count()`|Conta quantas vezes a substring aparece|

---

## 🔠 **3. Comparação de Strings**

|Função|Descrição|
|---|---|
|`strcmp($a, $b)`|Compara duas strings (sensível a maiúsculas)|
|`strcasecmp()`|Compara sem diferenciar maiúsculas e minúsculas|
|`strncmp($a, $b, $len)`|Compara os primeiros `n` caracteres|
|`strnatcmp()`|Compara "naturalmente" (ex: `10` > `2`)|
|`strnatcasecmp()`|Igual ao anterior, ignorando caixa|
|`hash_equals($a, $b)`|Comparação segura (evita timing attack)|

---

## 🧩 **4. Conversão e Codificação**

|Função|Descrição|
|---|---|
|`number_format($num, casas)`|Formata número com casas decimais|
|`htmlspecialchars($str)`|Escapa caracteres HTML|
|`htmlentities($str)`|Converte todos os caracteres especiais em entidades HTML|
|`html_entity_decode()`|Reverte `htmlentities()`|
|`addslashes($str)`|Adiciona barras antes de aspas (uso com SQL/strings internas)|
|`stripslashes($str)`|Remove as barras adicionadas|
|`bin2hex($str)`|Converte para hexadecimal|
|`hex2bin($str)`|Converte de hexadecimal para string|
|`base64_encode($str)`|Codifica em base64|
|`base64_decode($str)`|Decodifica de base64|

---

## 🧪 **5. Divisão e Junção de Strings**

|Função|Descrição|
|---|---|
|`explode($delim, $str)`|Divide a string em array|
|`implode($delim, $array)`|Junta um array em uma string|
|`str_split($str, $len)`|Divide string em array de caracteres|
|`join()`|Sinônimo de `implode()`|

---

## 🧵 **6. Formatação e Templates**

|Função|Descrição|
|---|---|
|`sprintf($template, ...)`|Formatação avançada tipo printf|
|`printf()`|Imprime string formatada|
|`vsprintf()`|Versão de `sprintf()` com array|
|`vprintf()`|Imprime com array|

---

## 🌐 **7. Funções Multibyte (UTF-8 Safe)**

Usadas para manipular strings com caracteres acentuados, emojis, etc.

|Função|Descrição|
|---|---|
|`mb_strlen($str)`|Conta número real de caracteres|
|`mb_substr($str, start, len)`|Extrai parte da string corretamente|
|`mb_strtolower($str)`|Converte para minúsculas (UTF-8)|
|`mb_strtoupper($str)`|Converte para maiúsculas (UTF-8)|
|`mb_convert_encoding()`|Converte entre encodings (ex: ISO-8859-1 → UTF-8)|
|`mb_strpos()`|Versão multibyte de `strpos()`|

> ⚠️ Requer `ext-mbstring` habilitada.

---

## 🧬 **8. Expressões Regulares (`preg_*`)**

|Função|Descrição|
|---|---|
|`preg_match($regex, $str)`|Verifica se há correspondência|
|`preg_match_all()`|Retorna todas as ocorrências|
|`preg_replace()`|Substitui partes da string com base em padrão|
|`preg_split()`|Divide string por padrão regex|
|`preg_grep()`|Filtra array com regex|

### Exemplo:

```php
$texto = "email@example.com";
if (preg_match("/^[\w\.-]+@[\w\.-]+\.\w+$/", $texto)) {
    echo "Email válido";
}
```

---

## 🛠️ **9. Diversas Utilidades**

|Função|Descrição|
|---|---|
|`nl2br($str)`|Converte `\n` em `<br>`|
|`wordwrap($str, width)`|Quebra linha automaticamente|
|`soundex($str)`|Representação fonética da palavra|
|`levenshtein($a, $b)`|Distância entre strings (correção ortográfica, fuzzy match)|
|`similar_text($a, $b, &$percent)`|Mede similaridade entre strings|

---

## 🔒 **10. Segurança ao Manipular Strings**

|Cenário|Função recomendada|
|---|---|
|Saída HTML|`htmlspecialchars()`|
|Manipular user input|`trim()`, `strip_tags()`|
|Evitar SQL injection|Use `prepared statements` (PDO/MySQLi)|
|Comparação segura|`hash_equals()`|

---

## ✅ Conclusão

Com esse conjunto de funções, você está preparado para **trabalhar com qualquer tipo de manipulação textual em PHP**, desde:

- Limpeza e formatação de dados
- Criação de relatórios
- Processamento de entradas de usuários
- Validações com regex
- Compatibilidade UTF-8 e internacionalização

---

### ✅ `strings_demo.php`

```php
<?php
declare(strict_types=1);

echo "========== 1. Criação ==========\n";
$saudacao = "Olá, Mundo!";
echo $saudacao . "\n";

echo "\n========== 2. Concatenação ==========\n";
$completo = "Olá" . " " . "PHP!";
echo $completo . "\n";

echo "\n========== 3. Interpolação ==========\n";
$nome = "Carlos";
echo "Bem-vindo, $nome!\n";
echo "Interpolação com chaves: {$nome}\n";

echo "\n========== 4. Acesso e Substring ==========\n";
$texto = "Programador";
echo "Primeira letra: " . $texto[0] . "\n";
echo "Substr(4, 3): " . substr($texto, 4, 3) . "\n";

echo "\n========== 5. Strings Multilinha ==========\n";
$heredoc = <<<TEXTO
Linha 1
Linha 2
Linha 3
TEXTO;
echo $heredoc . "\n";

echo "\n========== 6. Funções de Manipulação ==========\n";
$exemplo = "   PHP é incrível!   ";
echo "Trim: '" . trim($exemplo) . "'\n";
echo "Upper: " . strtoupper(trim($exemplo)) . "\n";
echo "Lower: " . strtolower(trim($exemplo)) . "\n";
echo "Ucfirst: " . ucfirst("ola mundo") . "\n";
echo "Ucwords: " . ucwords("ola mundo") . "\n";
echo "Replace: " . str_replace("incrível", "fantástico", $exemplo) . "\n";

echo "\n========== 7. Divisão e Junção ==========\n";
$palavras = explode(" ", trim($exemplo));
print_r($palavras);
echo implode("-", $palavras) . "\n";

echo "\n========== 8. Busca e Verificação ==========\n";
$frase = "PHP é poderoso e rápido";
echo "Contém 'rápido'? " . (str_contains($frase, "rápido") ? "Sim" : "Não") . "\n";
echo "Começa com 'PHP'? " . (str_starts_with($frase, "PHP") ? "Sim" : "Não") . "\n";
echo "Termina com 'lento'? " . (str_ends_with($frase, "lento") ? "Sim" : "Não") . "\n";
echo "Posição de 'poderoso': " . strpos($frase, "poderoso") . "\n";

echo "\n========== 9. Comparação ==========\n";
$a = "senha123";
$b = "senha123";
echo "Igual (hash_equals): " . (hash_equals($a, $b) ? "Sim" : "Não") . "\n";

echo "\n========== 10. Formatação ==========\n";
$preco = 1299.99;
echo sprintf("Preço formatado: R$ %.2f\n", $preco);

echo "\n========== 11. Codificação ==========\n";
$str = "Codificar";
$base64 = base64_encode($str);
echo "Base64: $base64\n";
echo "Decodificado: " . base64_decode($base64) . "\n";

echo "\n========== 12. Regex ==========\n";
$email = "usuario@dominio.com";
if (preg_match("/^[\w\-\.]+@[\w\-]+\.\w+$/", $email)) {
    echo "E-mail válido!\n";
}
$modificado = preg_replace("/[aeiou]/i", "*", "Expressao Regular");
echo "Regex replace: $modificado\n";

echo "\n========== 13. UTF-8 e Unicode ==========\n";
$emoji = "😊";
echo "mb_strlen: " . mb_strlen($emoji) . "\n";
echo "mb_substr: " . mb_substr("Olá 😊!", 4) . "\n";
$unicode = unpack("N", mb_convert_encoding($emoji, "UCS-4BE", "UTF-8"));
echo "Unicode code point: U+" . strtoupper(dechex($unicode[1])) . "\n";

echo "\n========== 14. Outras Utilitárias ==========\n";
$quebra = "linha1\nlinha2\nlinha3";
echo nl2br($quebra) . "\n";
echo wordwrap("Essa string será quebrada a cada 15 caracteres.", 15, "\n") . "\n";
echo "Soundex de 'teste': " . soundex("teste") . "\n";
echo "Levenshtein entre 'casa' e 'caso': " . levenshtein("casa", "caso") . "\n";
```

---

### ✅ Como Executar

**Via Terminal (CLI):**

```bash
php strings_demo.php
```

**Via Navegador:**

- Salve como `strings_demo.php`
- Coloque no diretório público (`htdocs`, `public`, etc.)
- Acesse via `http://localhost/strings_demo.php`