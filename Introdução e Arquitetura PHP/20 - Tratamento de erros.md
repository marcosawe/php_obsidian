# 🚀 **Guia Definitivo: Controle de Erros e Exceções em [[PHP]] 

---
## 1️⃣ **Operador de Supressão `@`**  
**O que faz?**  
Silencia mensagens de erro/warning de uma expressão.  

### 💻 Exemplo:  
```php
$arquivo = @file('arquivo_inexistente.txt'); // Nenhum warning será exibido
```  

### ⚠️ **Problemas e Alternativas:**  
- **O erro ainda ocorre internamente** (use `error_get_last()` para verificar).  
- **Má prática**: Esconde problemas reais. Prefira tratamento explícito.  

### ✅ **Uso Correto com `error_get_last()`:**  
```php
@unlink('arquivo_temporario.tmp');  
if ($erro = error_get_last()) {  
    echo "Falha silenciosa: " . $erro['message'];  
}  
```  

---

## 2️⃣ **Bloco `try-catch-finally`**  
**Para que serve?**  
Captura exceções de forma estruturada.  

### 💻 **Exemplo Básico:**  
```php
try {
    throw new Exception("Erro crítico!");  
} catch (Exception $e) {  
    echo "Erro capturado: " . $e->getMessage();  
} finally {  
    echo " Executa sempre!";  
}  
```  

### 🎯 **Quando Usar?**  
- Conexões com banco de dados.  
- Operações de I/O (arquivos, APIs).  
- Validações complexas.  

### 🔥 **Exemplo Avançado (Multi-Catch):**  
```php
try {
    // Código que pode falhar  
} catch (InvalidArgumentException $e) {  
    echo "Erro de argumento!";  
} catch (RuntimeException $e) {  
    echo "Erro em tempo de execução!";  
}  
```  

---

## 3️⃣ **Funções de Gerenciamento de Erros**  

### 🛠 **`set_error_handler()`**  
Define uma função personalizada para tratar **erros não fatais** (E_WARNING, E_NOTICE, etc.).  

```php
function meuTratador($errno, $errstr, $errfile, $errline) {  
    error_log("[ERRO $errno] $errstr em $errfile:$errline", 3, "erros.log");  
}  
set_error_handler('meuTratador');  
```  

### 🚨 **`set_exception_handler()`**  
Captura exceções **não tratadas** por `try-catch`.  

```php
set_exception_handler(function ($e) {  
    echo "Exceção não tratada: " . $e->getMessage();  
});  
```  

### 📌 **`trigger_error()`**  
Gera erros personalizados (útil para validações).  

```php
if ($idade < 18) {  
    trigger_error("Menor de idade!", E_USER_WARNING);  
}  
```  

### 📋 **Outras Funções Úteis:**  
| Função              | Descrição                           |     |
| ------------------- | ----------------------------------- | --- |
| `error_get_last()`  | Retorna o último erro ocorrido      |     |
| `error_log()`       | Grava erros em arquivo/syslog       |     |
| `error_reporting()` | Define quais erros serão reportados |     |

---

## 4️⃣ **Níveis de Erro no PHP**  
| Constante   | Descrição                       |     |
| ----------- | ------------------------------- | --- |
| `E_ERROR`   | Erros fatais (parada imediata)  |     |
| `E_WARNING` | Avisos (não param execução)     |     |
| `E_NOTICE`  | Notificações de código suspeito |     |
| `E_USER_*`  | Erros gerados manualmente       |     |
| `E_ALL`     | Todos os erros e avisos         |     |

**Exemplo:**  
```php
error_reporting(E_ALL & ~E_NOTICE); // Mostra tudo, exceto notices  
```  

---

## 5️⃣ **Sistema Completo de Tratamento de Erros**  
```php
// Configuração inicial  
error_reporting(E_ALL);  
ini_set('display_errors', 0); // Não mostra erros na tela  

// Log personalizado  
set_error_handler(function ($errno, $errstr, $errfile, $errline) {  
    error_log("[ERRO] $errstr em $errfile:$errline", 3, "var/log/php_errors.log");  
});  

// Exceções não tratadas  
set_exception_handler(function ($e) {  
    error_log("[EXCEÇÃO] " . $e->getMessage());  
    http_response_code(500);  
    echo "Erro interno. Contate o suporte.";  
});  

// Exemplo de uso  
try {  
    $database->connect();  
} catch (DatabaseException $e) {  
    echo "Falha no banco de dados: " . $e->getMessage();  
}  
```  

---

## 6️⃣ **Resumo Visual**  
```plaintext
📌 Supressão:  
   @funcao() → Oculta erros (evitar).  

📌 Try-Catch:  
   try { código } catch (Exception $e) { tratamento }  

📌 Handlers:  
   set_error_handler() → Erros não fatais  
   set_exception_handler() → Exceções globais  

📌 Funções:  
   trigger_error() → Dispara erro manual  
   error_log() → Salva em arquivo  
```  

---

## 7️⃣ **Dicas Profissionais**  
✅ **Ambiente de Desenvolvimento:**  
```php
error_reporting(E_ALL);  
ini_set('display_errors', 1);  
```  

❌ **Ambiente de Produção:**  
```php
error_reporting(0);  
ini_set('display_errors', 0);  
set_exception_handler(logToFileAndNotifyAdmin);  
```  

🛠 **Boas Práticas:**  
- Sempre use `try-catch` em operações críticas.  
- Logue erros em arquivo (**não mostre ao usuário**).  
- Use `Throwable` para capturar **todos os tipos de erro** (PHP 7+).  

---
