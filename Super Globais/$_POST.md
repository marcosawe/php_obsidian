# 📝 **$_POST em [[PHP]] — Guia Completo**

---

## ✅ **O que é `$_POST`?**

- **`$_POST`** é uma **superglobal em PHP** que armazena dados enviados por **requisições HTTP POST**.
    
- Normalmente usado em **formulários** que precisam **enviar informações de forma segura e não visível** na URL.
    
- **Não existe limite de tamanho no protocolo HTTP**, mas o PHP pode restringir via `post_max_size` no **php.ini**.
    

---

## 🧠 **Como Funciona?**

1. O cliente (navegador) envia dados via **método POST**.
    
2. O PHP **preenche o array `$_POST`** com os **valores enviados**.
    
3. Você **lê e manipula** esses dados no servidor.
    

---

## 📝 **HTML Necessário**

```html
<form action="processa.php" method="POST">
    <input type="text" name="nome">
    <input type="email" name="email">
    <button type="submit">Enviar</button>
</form>
```

---

## 💻 **Exemplo Básico no PHP**

```php
<?php
if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    echo "Nome: " . $_POST['nome'] . "<br>";
    echo "Email: " . $_POST['email'];
}
?>
```

---

## 🛠️ **Validação com `filter_input()`**

```php
<?php
if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $nome = filter_input(INPUT_POST, 'nome', FILTER_SANITIZE_STRING);
    $email = filter_input(INPUT_POST, 'email', FILTER_VALIDATE_EMAIL);

    if ($email) {
        echo "Nome: $nome <br> Email: $email";
    } else {
        echo "E-mail inválido!";
    }
}
?>
```

---

## ✅ **Vantagens do Método POST**

|Vantagem|Descrição|
|---|---|
|Invisibilidade na URL|Os dados não aparecem na barra do navegador|
|Capacidade de envio maior|Pode enviar **grandes volumes** de dados (dependendo da configuração do PHP)|
|Mais apropriado para dados sensíveis|Como senhas, dados pessoais, etc.|
|Suporte a arquivos|Requer `enctype="multipart/form-data"` para uploads via `$_FILES`|

---

## ⚠️ **Riscos e Cuidados**

|Risco|Solução|
|---|---|
|**Falsificação de Dados**|Valide sempre o conteúdo com `filter_input()` ou filtros personalizados|
|**CSRF (Cross-Site Request Forgery)**|Use tokens CSRF para verificar a origem da requisição|
|**Injeção de Scripts (XSS)**|Escape as saídas com `htmlspecialchars()`|
|**SQL Injection**|Use Prepared Statements (`PDO` ou `mysqli`) para consultas ao banco|

---

## ✅ **Checklist de Segurança**

1. ✅ Verifique se o método é **POST** com `$_SERVER['REQUEST_METHOD']`.
    
2. ✅ Valide **todos os dados recebidos**.
    
3. ✅ Use **Prepared Statements** ao interagir com bancos de dados.
    
4. ✅ Escape as saídas com **`htmlspecialchars()`**.
    
5. ✅ Implemente **tokens CSRF** em formulários importantes.
    

---

## 🚫 **O que NÃO Fazer**

|Erro Comum|Por que evitar?|
|---|---|
|Usar dados do POST diretamente no SQL|Pode abrir brecha para **SQL Injection**|
|Usar dados do POST diretamente no HTML|Pode abrir brecha para **XSS (Cross-Site Scripting)**|
|Assumir que o POST é seguro por ser oculto na URL|O POST pode ser **simulado facilmente** por um invasor|

---

## 🛠️ **Exemplo de Sistema Seguro com POST**

```php
<?php
session_start();

if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $token = filter_input(INPUT_POST, 'csrf_token', FILTER_SANITIZE_STRING);

    if ($token !== $_SESSION['csrf_token']) {
        die('Token CSRF inválido!');
    }

    $nome = filter_input(INPUT_POST, 'nome', FILTER_SANITIZE_STRING);
    $email = filter_input(INPUT_POST, 'email', FILTER_VALIDATE_EMAIL);

    if ($email) {
        echo "Nome: " . htmlspecialchars($nome) . "<br>Email: " . htmlspecialchars($email);
    } else {
        echo "E-mail inválido!";
    }
} else {
    $_SESSION['csrf_token'] = bin2hex(random_bytes(32));
    ?>
    <form method="POST">
        <input type="hidden" name="csrf_token" value="<?php echo $_SESSION['csrf_token']; ?>">
        <input type="text" name="nome">
        <input type="email" name="email">
        <button type="submit">Enviar</button>
    </form>
    <?php
}
?>
```

---

## ✅ **Resumo Visual**

|Ação|Melhor Prática|
|---|---|
|Enviar formulário|method="POST"|
|Verificar o método|`$_SERVER['REQUEST_METHOD'] === 'POST'`|
|Acessar dados|`$_POST['campo']`|
|Validar dados|`filter_input(INPUT_POST, ...)`|
|Proteger contra CSRF|Implementar tokens de verificação|
|Proteger contra XSS|`htmlspecialchars()` nas saídas|
|Proteger contra SQL Injection|Prepared Statements (`PDO`, `mysqli`)|

---

## 🏆 **Conclusão**

O **`$_POST`** é a **forma recomendada para envio seguro de dados** em PHP, mas deve ser usado **com responsabilidade**:

- ✅ **Valide tudo**
    
- ✅ **Proteja com CSRF tokens**
    
- ✅ **Escape as saídas**
    
- ✅ **Use SQL seguro**
    

---
