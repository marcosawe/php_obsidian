# 🗂️ **$_SESSION em [[PHP]] — Guia Completo e Profissional**

---

## ✅ **O que é $_SESSION?**

- É uma **superglobal em PHP** que permite armazenar **informações temporárias** entre múltiplas requisições HTTP do **mesmo usuário**.
    
- Diferente dos cookies, os dados da sessão **ficam armazenados no servidor**, e o cliente apenas recebe um **identificador (PHPSESSID)**.
    

---

## 🧠 **Como Funciona**

1. O PHP **cria um ID único** de sessão.
    
2. Esse ID é **armazenado como um cookie** no navegador.
    
3. O servidor **associa esse ID** aos **dados da sessão** em arquivos ou sistemas de armazenamento.
    
4. Em cada requisição, o PHP **resgata os dados da sessão** com base no ID.
    

---

## 📝 **Iniciando Sessões**

- **Obrigatório** chamar **`session_start()`** antes de acessar ou modificar qualquer `$_SESSION`.
    

```php
<?php
session_start();
?>
```

⚠️ **Observação Importante**

- `session_start()` deve ser chamado **antes de qualquer saída HTML ou echo**.
    

---

## 🧑‍💻 **Exemplo Básico de Uso**

```php
<?php
session_start();
$_SESSION['usuario'] = 'João';
echo "Bem-vindo, " . $_SESSION['usuario'];
?>
```

---

## ✅ **Persistência entre Páginas**

```php
// pagina1.php
<?php
session_start();
$_SESSION['cor_favorita'] = 'Azul';
?>
<a href="pagina2.php">Ir para a página 2</a>

// pagina2.php
<?php
session_start();
echo "Sua cor favorita é: " . $_SESSION['cor_favorita'];
?>
```

---

## 🛠️ **Verificando e Removendo Dados da Sessão**

```php
<?php
session_start();

if (isset($_SESSION['usuario'])) {
    echo "Usuário: " . $_SESSION['usuario'];
    unset($_SESSION['usuario']); // Remove apenas essa variável
} else {
    echo "Sessão não definida.";
}
?>
```

---

## 🧹 **Encerrando Sessões**

```php
<?php
session_start();
session_unset();    // Limpa todas as variáveis
session_destroy();  // Destroi a sessão atual
?>
```

---

## ⚙️ **Configurações Recomendadas**

```php
// Proteger contra JavaScript (acesso HTTP Only)
ini_set('session.cookie_httponly', 1);

// Exigir HTTPS para cookies de sessão
ini_set('session.cookie_secure', 1);

// Impedir reutilização de IDs antigos
ini_set('session.use_strict_mode', 1);
```

---

## 🔄 **Renovar o ID da Sessão (Evitar Hijacking)**

```php
<?php
session_start();
session_regenerate_id(true); // Gera novo ID e destrói o anterior
?>
```

---

## 🛡️ **Boas Práticas de Segurança**

|Boa Prática|Explicação|
|---|---|
|Usar `session_regenerate_id()`|Previne sequestro de sessão após login|
|Limpar sessões ao deslogar|Use `session_unset()` e `session_destroy()`|
|Proteger cookies|Use `Secure` e `HttpOnly` nas configurações|
|Controlar tempo de sessão|Implemente expiração de inatividade manualmente|
|Não armazenar objetos complexos|Armazene apenas dados simples (IDs, strings, números)|
|Não confiar apenas no ID|Faça validações adicionais (IP, User-Agent, etc)|

---

## 🧠 **Dicas Avançadas**

- **Gerenciar tempo de vida da sessão manualmente:**
    
    ```php
    session_start();
    if (!isset($_SESSION['inicio'])) {
        $_SESSION['inicio'] = time();
    } elseif (time() - $_SESSION['inicio'] > 1800) { // 30 minutos
        session_unset();
        session_destroy();
    }
    ```
    
- **Armazenar IDs e buscar dados reais no banco de dados, não em $_SESSION diretamente.**
    

---

## ✅ **Resumo Visual**

|Função/Operação|Descrição|
|---|---|
|`session_start()`|Inicia a sessão|
|`$_SESSION['chave']`|Armazena/recupera um valor|
|`isset($_SESSION['chave'])`|Verifica se existe|
|`unset($_SESSION['chave'])`|Remove uma variável específica|
|`session_unset()`|Limpa todas as variáveis da sessão|
|`session_destroy()`|Destroi a sessão atual|
|`session_regenerate_id()`|Gera um novo ID de sessão para segurança|

---

## 🏆 **Conclusão**

A superglobal `$_SESSION` é uma **ferramenta poderosa e segura** para:

- Gerenciar **estado do usuário** entre requisições HTTP.
    
- Manter usuários **logados**.
    
- Gerenciar **carrinhos de compra**.
    
- Proteger **áreas restritas**.
    

> _Mas deve ser usada com **responsabilidade e segurança**._

---
[[Sessões em PHP]]