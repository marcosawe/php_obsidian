# 🧼 **Tratamento de Dados de Formulário e Filtros de Sanitização em [[PHP]]**

---

## ✅ **Por que tratar dados de formulário?**

Porque **todo dado recebido pelo cliente é inseguro** até prova em contrário. É preciso:

- ✅ **Sanitizar** (limpar caracteres indesejados)
    
- ✅ **Validar** (confirmar formato correto)
    

Isso protege contra:

- ❌ **XSS (Cross-site scripting)**
    
- ❌ **SQL Injection**
    
- ❌ **Manipulação maliciosa de campos ocultos ou desabilitados**
    

---

## 📝 **1. Recebendo Dados com Segurança**

```php
// Método moderno e seguro
$nome = filter_input(INPUT_POST, 'nome', FILTER_SANITIZE_SPECIAL_CHARS);
$email = filter_input(INPUT_POST, 'email', FILTER_VALIDATE_EMAIL);
```

---

## ✅ **2. Filtros de Validação (`FILTER_VALIDATE_*`)**

Valida se o **formato** do dado é o esperado.

|Constante|Validação|
|---|---|
|`FILTER_VALIDATE_EMAIL`|Verifica se é um e-mail válido|
|`FILTER_VALIDATE_INT`|Verifica se é um número inteiro|
|`FILTER_VALIDATE_FLOAT`|Verifica se é um número decimal|
|`FILTER_VALIDATE_BOOLEAN`|Verifica se é `true/false`, `on/off`|
|`FILTER_VALIDATE_URL`|Verifica se é uma URL válida|
|`FILTER_VALIDATE_IP`|Verifica se é um IP (IPv4 ou IPv6)|
|`FILTER_VALIDATE_REGEXP`|Verifica com expressão regular personalizada|

### 📌 Exemplo:

```php
$idade = filter_input(INPUT_POST, 'idade', FILTER_VALIDATE_INT);
if ($idade === false) {
    echo "Idade inválida";
}
```

---

## 🧼 **3. Filtros de Sanitização (`FILTER_SANITIZE_*`)**

Remove ou converte caracteres indesejados, **sem validar o conteúdo**.

|Constante|Efeito|
|---|---|
|`FILTER_SANITIZE_STRING`|Remove tags e caracteres especiais|
|`FILTER_SANITIZE_EMAIL`|Remove caracteres inválidos para e-mails|
|`FILTER_SANITIZE_URL`|Remove caracteres inválidos para URLs|
|`FILTER_SANITIZE_NUMBER_INT`|Remove tudo, exceto dígitos e sinais|
|`FILTER_SANITIZE_NUMBER_FLOAT`|Remove tudo, exceto dígitos, ponto e sinal|
|`FILTER_SANITIZE_SPECIAL_CHARS`|Converte HTML em entidades|
|`FILTER_SANITIZE_FULL_SPECIAL_CHARS`|Igual ao anterior, mais seguro contra XSS|

### 📌 Exemplo:

```php
$nome = filter_input(INPUT_POST, 'nome', FILTER_SANITIZE_FULL_SPECIAL_CHARS);
```

---

## 🛡️ **4. Validação Manual + Sanitização**

```php
$nomeBruto = $_POST['nome'] ?? '';
$nome = htmlspecialchars(strip_tags(trim($nomeBruto)));

if (empty($nome)) {
    echo "O nome é obrigatório.";
}
```

---

## 🛠️ **5. Usando `filter_input_array()` para múltiplos campos**

```php
$dados = filter_input_array(INPUT_POST, [
    'nome' => FILTER_SANITIZE_STRING,
    'email' => FILTER_VALIDATE_EMAIL,
    'idade' => FILTER_VALIDATE_INT
]);

if (!$dados['email']) {
    echo "Email inválido!";
}
```

---

## 🔍 **6. Tratando campos booleanos (ex: checkbox)**

```php
$aceito = filter_input(INPUT_POST, 'aceito', FILTER_VALIDATE_BOOLEAN, FILTER_NULL_ON_FAILURE);

if ($aceito !== true) {
    echo "Você precisa aceitar os termos!";
}
```

---

## 📤 **7. Sanitização em saídas (`htmlspecialchars`)**

Mesmo dados válidos devem ser **escapados ao exibir** no HTML.

```php
echo htmlspecialchars($nome, ENT_QUOTES, 'UTF-8');
```

---

## ✅ **8. Filtro personalizado com Expressão Regular**

```php
$telefone = filter_input(INPUT_POST, 'telefone', FILTER_VALIDATE_REGEXP, [
    "options" => ["regexp" => "/^\([0-9]{2}\)\s?[0-9]{4,5}-[0-9]{4}$/"]
]);
```

---

## 🚫 **Erros comuns ao evitar**

|Erro|Correção|
|---|---|
|Usar dados do formulário diretamente|Sempre valide e sanitize|
|Usar `strip_tags` sozinho|Combine com `htmlspecialchars`|
|Esquecer `ENT_QUOTES` no escape|Use `htmlspecialchars(..., ENT_QUOTES)`|
|Confiar só na validação do HTML|Sempre revalide no PHP|

---

## ✅ **Resumo Visual: Funções e Filtros**

|Função|Uso|
|---|---|
|`filter_input()`|Lê e filtra uma variável|
|`filter_var()`|Filtra um valor já existente|
|`filter_input_array()`|Filtra vários campos ao mesmo tempo|
|`htmlspecialchars()`|Escapa saídas HTML para evitar XSS|
|`trim()`|Remove espaços do início e fim|
|`strip_tags()`|Remove tags HTML|

---

## 🧠 **Dica Profissional**

Valide assim:

```php
$email = filter_input(INPUT_POST, 'email', FILTER_VALIDATE_EMAIL);
if (!$email) die("E-mail inválido");

$nome = filter_input(INPUT_POST, 'nome', FILTER_SANITIZE_FULL_SPECIAL_CHARS);
echo "Bem-vindo, $nome!";
```

---

## 🏆 **Conclusão**

> Tratar dados de formulário **não é opcional** — é essencial para garantir:
> 
> - 🔐 Segurança
>     
> - 💡 Clareza nos erros
>     
> - 🧼 Higiene no armazenamento
>     

✅ Use **validação para garantir formato**,  
✅ Use **sanitização para remover lixo**,  
✅ Use **escapadores para proteger a saída**.

---

Se quiser, posso montar:

- 💻 Um formulário completo com **validação, feedback e tratamento sanitizado**.
    
- 📄 Uma tabela em PDF com **todos os filtros e exemplos prontos**.
    

Quer que eu prepare um projeto ou modelo? 😎🚀