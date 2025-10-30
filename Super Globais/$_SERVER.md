# 🌍 **$_SERVER em [[PHP]] — Guia Completo**

---

## ✅ **O Que é `$_SERVER`?**

`$_SERVER` é uma **superglobal** que fornece **informações do servidor**, do **ambiente de execução do script** e **detalhes da requisição HTTP**.

É um **array associativo** contendo **diversos dados úteis**, como:

- Caminho do script
    
- Método da requisição (GET, POST)
    
- Host, IP e agente do cliente
    
- URLs, query strings
    
- Variáveis de ambiente do servidor
    

---

## 🧠 **Como Funciona?**

Você acessa os valores usando a chave correspondente, por exemplo:

```php
echo $_SERVER['REQUEST_METHOD'];
echo $_SERVER['HTTP_USER_AGENT'];
```

---

## 📝 **Principais Chaves de `$_SERVER`**

|Chave|Descrição|
|---|---|
|`$_SERVER['PHP_SELF']`|Caminho do script em execução (atenção a XSS)|
|`$_SERVER['SCRIPT_NAME']`|Nome do script em execução|
|`$_SERVER['SERVER_NAME']`|Nome do servidor|
|`$_SERVER['SERVER_ADDR']`|Endereço IP do servidor|
|`$_SERVER['SERVER_PORT']`|Porta do servidor|
|`$_SERVER['REQUEST_METHOD']`|Método da requisição HTTP (GET, POST, etc.)|
|`$_SERVER['REQUEST_URI']`|Caminho e query string da requisição|
|`$_SERVER['QUERY_STRING']`|Apenas a query string (após o ?)|
|`$_SERVER['HTTP_HOST']`|Host informado na requisição (ex: [www.seusite.com](http://www.seusite.com/))|
|`$_SERVER['HTTP_USER_AGENT']`|Informações do navegador e sistema do usuário|
|`$_SERVER['HTTP_REFERER']`|Página de origem da requisição|
|`$_SERVER['REMOTE_ADDR']`|IP do cliente|
|`$_SERVER['REMOTE_PORT']`|Porta utilizada pelo cliente|
|`$_SERVER['SCRIPT_FILENAME']`|Caminho absoluto do script|
|`$_SERVER['DOCUMENT_ROOT']`|Raiz do servidor web|
|`$_SERVER['HTTPS']`|Indica se a requisição é segura (HTTPS)|
|`$_SERVER['SERVER_PROTOCOL']`|Protocolo da requisição (ex: HTTP/1.1)|
|`$_SERVER['REQUEST_TIME']`|Timestamp do momento da requisição|

---

## ✅ **Exemplos Práticos**

### 🧑‍💻 **Detectar o Método da Requisição**

```php
<?php
if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    echo "O formulário foi enviado via POST";
} else {
    echo "Requisição GET ou outro método";
}
?>
```

---

### 🧑‍💻 **Capturar a URL Completa**

```php
<?php
$urlCompleta = (isset($_SERVER['HTTPS']) && $_SERVER['HTTPS'] === 'on' ? "https" : "http");
$urlCompleta .= "://".$_SERVER['HTTP_HOST'].$_SERVER['REQUEST_URI'];
echo $urlCompleta;
?>
```

---

### 🧑‍💻 **Obter o IP do Usuário**

```php
<?php
echo "Seu IP é: " . $_SERVER['REMOTE_ADDR'];
?>
```

---

### 🧑‍💻 **Detectar o Navegador do Cliente**

```php
<?php
echo "Você está usando: " . $_SERVER['HTTP_USER_AGENT'];
?>
```

---

## ⚠️ **Cuidados de Segurança com `$_SERVER`**

|Risco|O que Fazer|
|---|---|
|**XSS com `PHP_SELF`**|Nunca usar diretamente em HTML sem `htmlspecialchars()`|
|**Host ou Referer manipuláveis**|Validar sempre `HTTP_HOST`, `HTTP_REFERER` antes de usar|
|**Falsificação do User Agent e IP**|Não confiar cegamente nesses dados, pois podem ser falsificados|

---

## ✅ **Exemplo Seguro com `PHP_SELF`**

```php
<?php
$seguro = htmlspecialchars($_SERVER['PHP_SELF'], ENT_QUOTES, 'UTF-8');
echo "<form action=\"$seguro\" method=\"post\">";
?>
```

---

## 🛠️ **Checklist de Uso Comum**

|Ação|Campo Recomendado|
|---|---|
|Descobrir o método da requisição|`$_SERVER['REQUEST_METHOD']`|
|Obter o domínio da requisição|`$_SERVER['HTTP_HOST']`|
|Construir a URL completa|`$_SERVER['REQUEST_URI']`, `$_SERVER['HTTP_HOST']`, `$_SERVER['HTTPS']`|
|Verificar protocolo (HTTP/HTTPS)|`$_SERVER['HTTPS']`|
|Detectar o IP do cliente|`$_SERVER['REMOTE_ADDR']`|
|Capturar User Agent|`$_SERVER['HTTP_USER_AGENT']`|

---

## ✅ **Resumo Visual**

|Chave|Exemplo de Valor|
|---|---|
|`PHP_SELF`|`/index.php`|
|`SERVER_NAME`|`localhost`|
|`HTTP_HOST`|`www.seusite.com`|
|`REQUEST_METHOD`|`GET`|
|`REQUEST_URI`|`/produtos.php?id=1`|
|`QUERY_STRING`|`id=1`|
|`HTTP_USER_AGENT`|`Mozilla/5.0 ...`|
|`REMOTE_ADDR`|`192.168.1.100`|
|`HTTPS`|`on` ou não definido|
|`DOCUMENT_ROOT`|`/var/www/html`|

---

## 🏆 **Conclusão**

- `$_SERVER` oferece **acesso completo ao ambiente da requisição e servidor**.
    
- **Útil para logs, segurança, redirecionamentos e personalizações**.
    
- Deve ser **usado com validação e sanitização** para evitar falhas de segurança.
    

---
