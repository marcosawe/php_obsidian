# 🌱 `$_ENV` em [[PHP]] — Guia Completo

---

## ✅ **O que é `$_ENV`?**

- `$_ENV` é uma **superglobal** que contém **variáveis de ambiente do sistema operacional** ou do **ambiente de execução PHP**.
    
- Usada para configurar valores que **não devem estar diretamente no código-fonte**, como:
    
    - credenciais de banco de dados,
        
    - chaves de API,
        
    - modo de execução (`dev`, `prod`, `test`),
        
    - URLs internas.
        

---

## 🧠 **Como as variáveis chegam ao `$_ENV`?**

Elas podem vir de:

|Fonte|Exemplo|
|---|---|
|Definidas diretamente no `php.ini`|`variables_order = "EGPCS"`|
|Arquivos `.env` + biblioteca (como `vlucas/phpdotenv`)|`.env` no projeto|
|Definidas no sistema (bash/env)|`export DB_NAME=meubanco`|
|Definidas via Apache/Nginx|`SetEnv VAR valor` (em `.htaccess`)|

---

## ✅ **Exemplo Prático Simples**

```php
// Terminal (Linux/macOS):
// export MODO_EXECUCAO=producao

// PHP
echo $_ENV['MODO_EXECUCAO']; // produção
```

---

## ✅ **Como Usar Arquivo `.env` (Recomendado)**

### 📁 Estrutura `.env`

```dotenv
APP_ENV=production
DB_HOST=localhost
DB_NAME=meubanco
DB_USER=root
DB_PASS=senha123
```

### 🧪 Exemplo com `vlucas/phpdotenv` (via Composer)

```bash
composer require vlucas/phpdotenv
```

```php
// index.php
require_once 'vendor/autoload.php';

$dotenv = Dotenv\Dotenv::createImmutable(__DIR__);
$dotenv->load();

// Agora pode acessar via:
echo $_ENV['APP_ENV'];
echo $_ENV['DB_HOST'];
```

---

## ✅ **Diferença entre `$_ENV`, `getenv()` e `putenv()`**

|Função / Variável|Descrição|Observações|
|---|---|---|
|`$_ENV`|Acesso direto às variáveis de ambiente|Precisa estar habilitado no php.ini|
|`getenv('VAR')`|Lê do ambiente, ideal para produção|Mais portável e direto|
|`putenv('VAR=VAL')`|Define dinamicamente uma variável no runtime|Volátil (vale apenas para execução atual)|

### ✅ Exemplo com `getenv()`

```php
echo getenv('DB_NAME');
```

---

## 🛠️ **Como configurar no `php.ini`**

```ini
variables_order = "EGPCS"  ; Garante que o $_ENV seja preenchido
```

Se `E` estiver faltando, `$_ENV` ficará **vazio**.

---

## 📌 **Usos Comuns em Projetos**

|Cenário|Variáveis comuns|
|---|---|
|Configuração de banco de dados|`DB_HOST`, `DB_USER`, `DB_PASS`, `DB_NAME`|
|Modo da aplicação (ambiente)|`APP_ENV=production` / `development`|
|URLs internas / externas|`API_URL`, `APP_URL`, `BASE_URL`|
|Chaves de segurança ou tokens|`JWT_SECRET`, `API_KEY`, `APP_SECRET`|

---

## ⚠️ **Boas Práticas**

|Prática|Por quê?|
|---|---|
|❌ Não faça commit do `.env`|Pode expor segredos|
|✅ Crie um `.env.example`|Para indicar o que é necessário|
|✅ Use `getenv()` ou `$_ENV` via dotenv|Para maior segurança e flexibilidade|
|✅ Use `.gitignore` para `.env`|Evita exposição acidental|
|✅ Trate valores ausentes|Sempre verifique se a variável está definida|

```php
$host = $_ENV['DB_HOST'] ?? 'localhost';
```

---

## ✅ **Resumo Visual**

|Método|Acesso a variáveis|Recomendado para produção?|Requer `.env`?|
|---|---|---|---|
|`$_ENV`|Sim|Sim, com cuidado|Não (mas comum com dotenv)|
|`getenv()`|Sim|✅ Sim|Não|
|`putenv()`|Define em tempo real|Não recomendado para produção|Não|

---

## 🏆 **Conclusão**

A superglobal `$_ENV` é essencial para:

- Configurações **seguras e flexíveis**
    
- Separar código de **variáveis sensíveis**
    
- Tornar sistemas **mais portáveis** e adaptáveis por ambiente
    

> Use `$_ENV` com bibliotecas como **phpdotenv** para maior controle e segurança.

---

Posso montar para você:

- ✅ Um projeto com suporte `.env` pronto para usar.
    
- ✅ Um script de configuração que valida variáveis obrigatórias.
    

Quer que eu prepare? 🚀📦