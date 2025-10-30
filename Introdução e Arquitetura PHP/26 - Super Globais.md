# 🌐 **Guia Completo das Superglobais em [[PHP]]**

---

## ✅ **O que são Superglobais?**

As **Superglobais** são variáveis especiais internas do PHP, que estão **disponíveis em qualquer lugar** do script (escopo global ou local) sem a necessidade de serem declaradas como `global`.

Elas fornecem **acesso fácil a dados da requisição HTTP, do servidor, do ambiente, das sessões, dos cookies, entre outros contextos.**

---

## 📝 **Lista Oficial das Superglobais em PHP**

|Superglobal|O que faz / Representa|
|---|---|
|`$GLOBALS`|Todas as variáveis globais|
|`$_SERVER`|Informações do servidor e do ambiente da execução|
|`$_GET`|Dados enviados pela URL (query string)|
|`$_POST`|Dados enviados via formulário HTTP POST|
|`$_FILES`|Dados de arquivos enviados via upload|
|`$_COOKIE`|Dados armazenados no navegador do cliente|
|`$_SESSION`|Variáveis de sessão que persistem entre as requisições|
|`$_REQUEST`|Combinação de dados de `$_GET`, `$_POST` e `$_COOKIE`|
|`$_ENV`|Variáveis de ambiente definidas no servidor|

---

## ✅ **Detalhamento com Exemplos e Boas Práticas**

---

### 1. 🟢 **[[$GLOBALS]] - Todas as Variáveis Globais**

Permite acessar variáveis globais dentro de qualquer função ou escopo.

```php
<?php
$a = 5;
$b = 10;

function soma() {
    $GLOBALS['resultado'] = $GLOBALS['a'] + $GLOBALS['b'];
}

soma();
echo $resultado; // 15
?>
```

**🚫 Cuidados:**  
Evite usar em excesso, pois dificulta o controle do escopo e pode gerar conflitos.

---

### 2. 🟢 **[[$_SERVER]] - Informações do Servidor**

Oferece informações sobre o servidor, ambiente e a requisição HTTP atual.

```php
<?php
echo $_SERVER['SERVER_NAME'];    // Ex: localhost
echo $_SERVER['REQUEST_URI'];    // Ex: /index.php?acao=editar
echo $_SERVER['HTTP_USER_AGENT']; // Ex: Mozilla/5.0...
?>
```

|Exemplo de Índices Comuns|Descrição|
|---|---|
|`PHP_SELF`|Script em execução|
|`SERVER_NAME`|Nome do servidor|
|`REQUEST_METHOD`|Método da requisição (GET/POST)|
|`HTTP_USER_AGENT`|Navegador do cliente|
|`REQUEST_URI`|Caminho completo da URL|

---

### 3. 🟢 **[[$_GET]] - Dados da Query String**

Recebe dados enviados pela URL (método GET).

**Exemplo de URL:**  
`http://meusite.com/pagina.php?nome=Joao&idade=30`

```php
<?php
echo $_GET['nome'];  // Joao
echo $_GET['idade']; // 30
?>
```

**✅ Boas práticas:**

- Use `filter_input(INPUT_GET, 'parametro', filtro)` para validação.
    

---

### 4. 🟢 **[[$_POST]] - Dados de Formulários**

Recebe dados de formulários enviados por POST.

```php
<?php
if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $email = filter_input(INPUT_POST, 'email', FILTER_VALIDATE_EMAIL);
    echo $email;
}
?>
```

**✅ Boas práticas:**

- Valide e sanitize sempre.
    
- Use `filter_input()`.
    

---

### 5. 🟢 **[[$_FILES]] - Upload de Arquivos**

Manipula arquivos enviados via formulário com `enctype="multipart/form-data"`.

```php
<?php
if (isset($_FILES['arquivo'])) {
    $nome = $_FILES['arquivo']['name'];
    $tmp = $_FILES['arquivo']['tmp_name'];
    move_uploaded_file($tmp, "uploads/" . $nome);
}
?>
```

| Índice     | O que representa               |
| ---------- | ------------------------------ |
| `name`     | Nome original do arquivo       |
| `type`     | Tipo MIME                      |
| `tmp_name` | Caminho temporário no servidor |
| `error`    | Código de erro (0 = sucesso)   |
| `size`     | Tamanho do arquivo em bytes    |

---

### 6. 🟢 **[[$_COOKIE]] - Dados do Navegador do Cliente**

Lê cookies enviados pelo navegador.

```php
<?php
setcookie('usuario', 'Joao', time() + 3600); // cria o cookie

echo $_COOKIE['usuario']; // lê o cookie
?>
```

**✅ Boas práticas:**

- Defina cookies com `Secure`, `HttpOnly` e `SameSite` quando possível.
    

---

### 7. 🟢 **[[$_SESSION]] - Dados de Sessão**

Armazena dados do usuário durante a navegação.

```php
<?php
session_start();
$_SESSION['usuario'] = 'Joao';
echo $_SESSION['usuario'];
?>
```

**✅ Boas práticas:**

- Sempre use `session_start()` antes de manipular sessões.
    
- Proteja a sessão contra hijacking com `session_regenerate_id()`.
    

---

### 8. 🟢 **[[$_REQUEST]] - Combinação de GET, POST e COOKIE**

Mistura dados de `$_GET`, `$_POST` e `$_COOKIE` (ordem depende da configuração do PHP).

```php
<?php
echo $_REQUEST['usuario'];
?>
```

**🚫 Cuidados:**  
Use apenas em casos muito específicos. Prefira usar `$_GET` ou `$_POST` diretamente para evitar ambiguidades.

---

### 9. 🟢 **[[$_ENV]] - Variáveis de Ambiente**

Fornece acesso a variáveis do ambiente do servidor.

```php
<?php
print_r($_ENV);
```

- Muito usado com bibliotecas `.env`, como o **vlucas/phpdotenv**.
    

---

## ✅ **Resumo Visual das Superglobais**

|Superglobal|O que Faz|
|---|---|
|`$GLOBALS`|Todas as variáveis globais|
|`$_SERVER`|Dados do servidor e da requisição HTTP|
|`$_GET`|Dados enviados pela URL (query string)|
|`$_POST`|Dados de formulários via POST|
|`$_FILES`|Dados de arquivos enviados via upload|
|`$_COOKIE`|Dados armazenados no navegador|
|`$_SESSION`|Dados persistentes da sessão|
|`$_REQUEST`|Combinação de GET, POST e COOKIE|
|`$_ENV`|Variáveis do ambiente (servidor, sistema)|

---

## ✅ **Cuidados de Segurança com Superglobais**

|Risco|O que fazer|
|---|---|
|XSS (Cross-Site Scripting)|Escape de saída com `htmlspecialchars()`|
|SQL Injection|Usar Prepared Statements (`PDO`, `mysqli`)|
|Manipulação de Cookies|Validar e nunca confiar em valores diretamente|
|Hijacking de Sessão|Regenerar ID de sessão após login|
|Armazenamento de Dados|Evitar gravar informações sensíveis em cookies ou URLs|

---

## ✅ **Conclusão**

As **superglobais do PHP** são essenciais para o desenvolvimento web, fornecendo acesso completo a:

- Dados da **requisição** (GET, POST, FILES).
    
- **Ambiente** e **servidor**.
    
- **Sessões** e **cookies** do usuário.
    

> **Regra de ouro**:  
> _"Sempre valide e sanitize o que vem de fora do seu código."_  
> Qualquer dado recebido por superglobais deve ser tratado como **potencialmente inseguro** até ser validado.

---

Posso te ajudar a transformar isso em:

- 📄 **Material em PDF**
    
- 🧑‍💻 **Projetos demonstrativos usando cada superglobal**
    
- 🗂️ **Mapa mental visual**
    

Deseja algum desses? 🚀✅