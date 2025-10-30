# 🍪 **Diretivas de Armazenamento de Cookies no [[PHP]]**

---

## 📚 **Principais Diretivas de Cookies**

|Diretiva|O que faz|
|---|---|
|`Expires`|Define **quando** o cookie deve **expirar**|
|`Max-Age`|Tempo de vida do cookie em **segundos**|
|`Domain`|Domínio que pode acessar o cookie|
|`Path`|Caminho da URL que pode acessar o cookie|
|`Secure`|Enviar **somente** se a conexão for **HTTPS**|
|`HttpOnly`|Impede acesso via **JavaScript** (protege contra XSS)|
|`SameSite`|Controla envio em requisições **entre sites** (protege CSRF)|

---

## ✏️ **Explicação Detalhada de Cada Diretiva**

---

### 📅 1. `Expires`

Define **uma data e hora exatas** para o cookie **expirar** e ser removido pelo navegador.

- Formato: **timestamp Unix** ou string no formato HTTP (GMT).
    
- Se não for definido, o cookie é chamado de **cookie de sessão** (dura até fechar o navegador).
    

**Exemplo PHP:**

```php
setcookie('usuario', 'João', time() + (86400)); // 1 dia
```

- `time() + 86400` → agora + 24 horas.
    

---

### ⏳ 2. `Max-Age`

Define **quantos segundos** o cookie deve viver a partir do momento que foi definido.

- Alternativa moderna a `Expires`.
    
- `Max-Age=0` remove imediatamente o cookie.
    

**Exemplo em HTTP:**

```http
Set-Cookie: usuario=João; Max-Age=3600
```

No PHP puro, não se define `Max-Age` diretamente via `setcookie()`, mas **ao enviar cabeçalhos customizados**, sim.

---

### 🌍 3. `Domain`

Especifica **em qual domínio** o cookie estará disponível.

- Se não for especificado, o cookie estará disponível apenas no domínio onde foi criado.
    
- **Cuidado**: ao usar `.seudominio.com`, o cookie será válido para **todos os subdomínios**.
    

**Exemplo:**

```php
setcookie('preferencias', 'escuro', time() + 3600, '/', '.meusite.com');
```

---

### 🛤️ 4. `Path`

Define **em qual caminho** da URL o cookie é válido.

- Se o caminho não corresponder, o cookie não será enviado pelo navegador.
    

**Exemplo:**

```php
setcookie('filtro', 'livros', time() + 3600, '/loja');
```

- Este cookie só estará disponível em `http://site.com/loja/` e abaixo.
    

---

### 🔒 5. `Secure`

Indica que o cookie **só deve ser transmitido via HTTPS**.

- Protege contra ataques de interceptação **(Man-In-The-Middle)**.
    
- Nunca envie cookies sensíveis sem `Secure`.
    

**Exemplo:**

```php
setcookie('sessao', 'xyz', time() + 3600, '/', '', true);
```

- O último `true` ativa o `Secure`.
    

---

### 🚫 6. `HttpOnly`

Impede que o cookie seja **acessível via JavaScript** (`document.cookie`).

- Protege contra ataques **XSS** (Cross-Site Scripting).
    

**Exemplo:**

```php
setcookie('sessao', 'xyz', time() + 3600, '/', '', true, true);
```

- O último `true` também ativa `HttpOnly`.
    

---

### 🛡️ 7. `SameSite`

Controla **como e quando** os cookies são enviados em **requisições entre sites**.  
Evita ataques **CSRF (Cross-Site Request Forgery)**.

Valores possíveis:

- `Strict` → **Nunca** enviar cookies em requisições cross-site (mais seguro).
    
- `Lax` → Envia cookies em **navegação normal**, mas **não** em requisições programáticas (`fetch`, `iframe`, etc.).
    
- `None` → Envia cookies em **todas as requisições**, **mas exige `Secure=true`**.
    

**Exemplo moderno em PHP 7.3+:**

```php
setcookie('token', 'abc123', [
    'expires' => time() + 3600,
    'path' => '/',
    'domain' => 'seusite.com',
    'secure' => true,
    'httponly' => true,
    'samesite' => 'Strict'
]);
```

---

## 💻 **Exemplo Completo de Cookie Seguro**

```php
<?php
setcookie(
    'autenticado', 
    'true', 
    [
        'expires' => time() + 3600,        // 1 hora
        'path' => '/',
        'domain' => 'meusite.com',
        'secure' => true,                  // HTTPS obrigatório
        'httponly' => true,                 // JS não acessa
        'samesite' => 'Strict'              // Proteção CSRF máxima
    ]
);
?>
```

---

# 🔥 **Resumo Visual: Diretivas de Armazenamento**

|Diretiva|Função|
|:--|:--|
|Expires|Data exata de expiração|
|Max-Age|Duração em segundos|
|Domain|Domínio onde o cookie é válido|
|Path|Caminho onde o cookie é válido|
|Secure|Só enviar via HTTPS|
|HttpOnly|Protege contra acesso JavaScript|
|SameSite|Protege contra CSRF|

---

# ✅ **Conclusão**

Cookies são fundamentais para muitas aplicações modernas, mas **sem configurar corretamente suas diretivas** você:

- Perde segurança,
    
- Deixa dados sensíveis vulneráveis,
    
- Pode ter problemas de integridade de sessão.
    

Então **sempre defina**:

- `Secure`
    
- `HttpOnly`
    
- `SameSite`
    

em cookies sensíveis!

---
# 🚫 **O Que NÃO Deve Ser Armazenado em Cookies**

Apesar dos cookies serem úteis, **existem dados que jamais deveriam ser guardados neles**. Vamos listar:

---

|❌ **O que NÃO armazenar**|❌ **Por quê?**|
|---|---|
|**Senhas**|Podem ser facilmente interceptadas ou lidas|
|**Tokens de acesso sem proteção extra**|Podem permitir sequestro de sessão|
|**Informações bancárias**|Violação grave de segurança e LGPD/GDPR|
|**Dados pessoais sensíveis** (CPF, RG, endereço completo)|Altíssimo risco de vazamento|
|**IDs de sessão brutos (`session_id()`)**|Permite ataque de fixação de sessão (Session Fixation)|
|**Dados que podem ser manipulados para ganhos** (preço de produto, desconto)|Fácil para o usuário forjar descontos ou explorar falhas|
|**Arrays grandes ou estruturas pesadas**|Cookies têm limite de tamanho (~4KB) e impactam performance|
|**Scripts ou HTML**|Risco de XSS e injeção maliciosa|

---

# 🔥 **Exemplos do que NÃO fazer**

### 🚫 1. Não grave senhas:

php

CopiarEditar

`// ERRO grave setcookie('senha', 'minhaSenha123', time() + 3600);`

> Melhor: salve apenas um **token seguro** no servidor e referencie via ID de sessão.

---

### 🚫 2. Não grave preços ou quantidades sem verificação:

php

CopiarEditar

`// ERRO: o cliente pode alterar isso e burlar o sistema setcookie('preco', '10.00', time() + 3600);`

> Melhor: manter essas informações **no banco de dados** ou **no servidor via sessão**.

---

### 🚫 3. Não armazene objetos ou arrays grandes:

php

CopiarEditar

`// ERRO: cookies são pequenos e devem ser simples setcookie('dados', serialize($grandeArray), time() + 3600);`

> Melhor: **armazenar apenas identificadores** e **recuperar informações do lado servidor**.

---

# 📖 **Melhor Estratégia para Cookies Seguros**

✔️ Salve **apenas identificadores** curtos (ex: IDs, chaves de sessão).  
✔️ Se necessário, use cookies para guardar **preferências** (tema, idioma), **não dados sensíveis**.  
✔️ Combine Cookies + **validação no servidor** sempre.