# 🍪 **Tudo Sobre Cookies em [[PHP]]**

---

## 🔍 **O que são Cookies?**

Cookies são **pequenos arquivos** (pequenas informações) que o servidor envia e armazena **no navegador do cliente**. Eles são usados para:

- Lembrar preferências do usuário.
    
- Manter o usuário logado.
    
- Rastrear sessões, comportamento, etc.
    
- Gerenciar "carrinhos" em e-commerce.
    

Cada cookie é enviado **automaticamente em toda requisição** HTTP subsequente enquanto ele estiver válido.

---

## 📚 **Funções Principais para Trabalhar com Cookies**

|Função|Descrição|
|---|---|
|`setcookie()`|Cria/atualiza um cookie no navegador|
|`$_COOKIE`|Superglobal que lê cookies enviados pelo navegador|
|`setrawcookie()`|Como `setcookie()`, mas sem codificar automaticamente os valores|

---

## 🛠️ **Sintaxe do `setcookie()`**

```php
bool setcookie(
    string $name,
    string $value = "",
    int $expires = 0,
    string $path = "",
    string $domain = "",
    bool $secure = false,
    bool $httponly = false
);
```

|Parâmetro|Explicação|
|---|---|
|`name`|Nome do cookie|
|`value`|Valor do cookie|
|`expires`|Data de expiração (timestamp Unix)|
|`path`|Caminho válido para o cookie|
|`domain`|Domínio válido|
|`secure`|Enviar somente via HTTPS|
|`httponly`|Tornar inacessível via JavaScript (melhor segurança)|

---

## ✏️ **Criando um Cookie Básico**

```php
<?php
setcookie('usuario', 'João', time() + (3600)); // Expira em 1 hora
?>
```

- **Nome**: `usuario`
    
- **Valor**: `João`
    
- **Duração**: 1 hora
    

---

## 📖 **Lendo Cookies com `$_COOKIE`**

```php
<?php
if (isset($_COOKIE['usuario'])) {
    echo "Bem-vindo de volta, ".$_COOKIE['usuario']."!";
} else {
    echo "Olá, visitante!";
}
?>
```

---

## 🚮 **Apagando (Deletando) Cookies**

Para excluir um cookie, basta **definir uma data de expiração no passado**:

```php
<?php
setcookie('usuario', '', time() - 3600); // Cookie expirado
?>
```

---

## 🔒 **Cookies Seguros e Protegidos**

Sempre defina cookies sensíveis como **Secure** e **HttpOnly** para proteger contra ataques:

```php
<?php
setcookie(
    'sessao_secreta', 
    bin2hex(random_bytes(32)),
    time() + (3600),
    '/',
    'seusite.com',
    true,   // Secure: apenas via HTTPS
    true    // HttpOnly: inacessível via JS
);
?>
```

---

## 🌐 **Definindo Cookies para Subdomínios**

Exemplo: um cookie válido para `blog.seusite.com` e `www.seusite.com`:

```php
<?php
setcookie('idioma', 'pt-BR', time() + 86400, '/', '.seusite.com');
?>
```

---

# 🛡️ **Boas Práticas de Segurança com Cookies**

|Prática|Motivo|
|---|---|
|**Use Secure**|Evita envio do cookie em conexões HTTP|
|**Use HttpOnly**|Evita acesso por JavaScript (protege contra XSS)|
|**Use SameSite=Strict ou Lax**|Protege contra CSRF atacando navegações cruzadas|
|**Sempre criptografe dados sensíveis**|Nunca armazene senhas diretamente|
|**Valide cookies recebidos**|Nunca confie no conteúdo dos cookies|

Exemplo de configuração moderna usando **opções**:

```php
<?php
setcookie('meu_cookie', 'valor', [
    'expires' => time() + 3600,
    'path' => '/',
    'domain' => 'seusite.com',
    'secure' => true,
    'httponly' => true,
    'samesite' => 'Strict'
]);
?>
```

---

# 📦 **Exemplo Completo: Sistema de Lembrar Usuário**

**1. Definindo o cookie no login:**

```php
<?php
if ($_POST['lembrar']) {
    setcookie('usuario', $_POST['nome'], time() + (86400 * 30)); // 30 dias
}
?>
```

**2. Recuperando o usuário automaticamente:**

```php
<?php
if (isset($_COOKIE['usuario'])) {
    echo "Bem-vindo novamente, ".$_COOKIE['usuario']."!";
} else {
    echo "Por favor, faça login.";
}
?>
```

---

# 🧠 **Resumo Rápido: Cookies em PHP**

|Ação|Função|
|:--|:--|
|Criar/Atualizar cookie|`setcookie()`|
|Ler cookies|`$_COOKIE`|
|Excluir cookie|`setcookie('nome', '', time() - 3600)`|

- **Cookies são armazenados no navegador**.
    
- **Sessões são armazenadas no servidor** (com um cookie de identificação).
    
- **Sempre proteja cookies sensíveis**!
    

---

# ✅ **Conclusão**

Cookies são extremamente úteis para manter informações entre requisições HTTP, porém precisam ser usados com **cuidado de segurança**, especialmente em sistemas de login e preferências de usuário.