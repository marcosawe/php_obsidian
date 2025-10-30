# 🍪 `$_COOKIE` em PHP — Guia Completo

---

## ✅ O que é `$_COOKIE`?

- `$_COOKIE` é uma superglobal que permite **acessar cookies armazenados no navegador do cliente**.
    
- Cookies são **pequenos pedaços de dados** (até 4 KB) que o servidor **envia para o cliente**, e o navegador os envia de volta em **todas as requisições subsequentes** para o mesmo domínio.
    

---

## 🧠 Como funciona?

1. O servidor **define um cookie** com `setcookie()`.
    
2. O navegador armazena e envia esse cookie **automaticamente** em cada nova requisição.
    
3. O PHP disponibiliza os valores desses cookies via `$_COOKIE`.
    

---

## ✅ Criando Cookies com `setcookie()`

```php
<?php
setcookie('usuario', 'Joao', time() + 3600); // 1 hora de duração
?>
```

### Parâmetros:

```php
setcookie(
  string $name,
  string $value = "",
  int $expires = 0,
  string $path = "",
  string $domain = "",
  bool $secure = false,
  bool $httponly = false
);
```

---

## ✅ Acessando Cookies com `$_COOKIE`

```php
<?php
if (isset($_COOKIE['usuario'])) {
    echo "Olá, " . $_COOKIE['usuario'];
} else {
    echo "Usuário não identificado.";
}
?>
```

---

## ✅ Usando o array de opções (PHP 7.3+)

```php
setcookie('tema', 'escuro', [
  'expires' => time() + 86400,
  'path' => '/',
  'domain' => 'meusite.com',
  'secure' => true,
  'httponly' => true,
  'samesite' => 'Strict'
]);
```

---

## ✅ Lendo e exibindo múltiplos cookies

```php
foreach ($_COOKIE as $nome => $valor) {
    echo "<p><strong>$nome:</strong> $valor</p>";
}
```

---

## ⚙️ Diretivas de Armazenamento (Boas Práticas)

|Opção|Descrição|
|---|---|
|`expires`|Tempo em que o cookie **expira** (timestamp)|
|`path`|Caminho onde o cookie será enviado (`/` = todo o domínio)|
|`domain`|Domínio válido para o cookie (`.meudominio.com` inclui subdomínios)|
|`secure`|Enviado **somente via HTTPS**|
|`httponly`|Inacessível via JavaScript (mitiga XSS)|
|`samesite`|Protege contra CSRF (`Lax`, `Strict`, `None`)|

---

## ⚠️ Cuidados e Limitações

|Risco/Problema|Detalhe e Solução|
|---|---|
|🚫 **Não armazenar dados sensíveis**|Cookies são visíveis e modificáveis no navegador|
|⛔ **Limite de 4 KB por cookie**|Use para dados pequenos e não estruturados|
|⚠️ **Não usar cookies inseguros**|Sempre use `httponly`, `secure` e `samesite`|
|⚠️ **Set-Cookie deve vir antes de qualquer saída**|`setcookie()` **antes de `echo` ou HTML`|

---

## 🧪 Exemplo Completo

### 1. Definir um cookie:

```php
<?php
setcookie('tema', 'escuro', time() + 3600, "/", "", true, true);
?>
```

### 2. Acessar o cookie:

```php
<?php
if (isset($_COOKIE['tema'])) {
    echo "Tema escolhido: " . htmlspecialchars($_COOKIE['tema']);
}
?>
```

---

## ✅ Excluindo Cookies

```php
setcookie('tema', '', time() - 3600); // Expiração no passado
```

---

## 🧠 Diferença entre `$_COOKIE` e `setcookie()`

|Função / Variável|Serve para...|
|---|---|
|`setcookie()`|**Definir ou alterar** um cookie (resposta do servidor)|
|`$_COOKIE`|**Ler o valor** do cookie já armazenado no navegador|

---

## ✅ Cookies e Segurança

### 🔐 Proteções recomendadas:

```php
setcookie('sessao', 'abc123', [
  'expires' => time() + 3600,
  'path' => '/',
  'secure' => true,         // HTTPS apenas
  'httponly' => true,       // JavaScript não acessa
  'samesite' => 'Strict'    // Evita envio entre sites
]);
```

---

## ✅ Alternativas modernas

- Use `$_SESSION` para dados sensíveis (ficam no servidor).
    
- Cookies devem ser usados para:
    
    - lembrar preferências de usuário (tema, idioma),
        
    - identificar um token de sessão (sem os dados em si),
        
    - armazenar _flags_ simples (ex: “usuário viu tutorial”).
        

---

## ✅ Resumo Visual

|Ação|Código PHP|
|---|---|
|Criar cookie simples|`setcookie('nome', 'valor')`|
|Criar cookie seguro|`setcookie('nome', 'valor', [...options])`|
|Ler cookie|`$_COOKIE['nome']`|
|Verificar existência|`isset($_COOKIE['nome'])`|
|Apagar cookie|`setcookie('nome', '', time() - 3600)`|

---

## 🏁 Conclusão

- **Cookies são úteis**, mas devem ser **usados com responsabilidade**.
    
- Armazene **apenas dados simples**, e use `$_SESSION` para dados mais importantes.
    
- Sempre aplique as **diretivas de segurança** recomendadas (`Secure`, `HttpOnly`, `SameSite`).
    

---

Se quiser, posso montar:

- ✅ Uma interface de **gerenciamento de cookies com opções e feedback**
    
- ✅ Um **comparativo visual** entre `$_COOKIE`, `$_SESSION`, `localStorage`
    

Quer que eu gere algum exemplo para você? 😎🚀