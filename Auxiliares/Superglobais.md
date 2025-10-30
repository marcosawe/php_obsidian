# 🔍 Superglobais em [[PHP]]: Guia Completo e Detalhado

As superglobais em PHP são variáveis internas que estão sempre disponíveis em todos os escopos, independentemente de onde você esteja no código. Elas são essenciais para o desenvolvimento web, pois fornecem acesso a informações cruciais sobre requisições, servidores, sessões e muito mais.

---

# 📌 Lista das Superglobais Principais

- `$_GET` – Dados de requisições GET
    
- `$_POST` – Dados de requisições POST
    
- `$_REQUEST` – Combinação de GET, POST e COOKIE
    
- `$_SERVER` – Informações do servidor e ambiente
    
- `$_SESSION` – Variáveis de sessão
    
- `$_COOKIE` – Cookies HTTP
    
- `$_FILES` – Dados de upload de arquivos
    
- `$_ENV` – Variáveis de ambiente
    
- `$GLOBALS` – Todas variáveis globais
    

---

# 🧠 Superglobais - Uso Completo + Métodos Necessários

---

## 1. `$_GET` — Parâmetros de URL

✅ **Métodos e Boas Práticas para Usar $_GET:**

- `filter_input(INPUT_GET, 'campo', filtro)`
    
- `isset($_GET['campo'])`
    
- `htmlspecialchars()` (para proteger a saída)
    

---

📝 O que contém:

- Valores passados na URL via método GET (query string)
    

🔍 Exemplo Prático:

```php
// URL: http://site.com/?nome=João&idade=30
echo $_GET['nome'];  // João
echo $_GET['idade']; // 30
```

🛠 Boas Práticas:

```php
// Sempre validar e sanitizar dados GET
$nome = filter_input(INPUT_GET, 'nome', FILTER_SANITIZE_STRING);
$idade = filter_input(INPUT_GET, 'idade', FILTER_VALIDATE_INT);

if ($idade === false || $idade < 0) {
    die("Idade inválida!");
}
```

⚠️ Segurança:

- Nunca confie em dados GET sem validação
    
- Use para dados não sensíveis (nunca senhas)
    
- Limite o tamanho (URLs têm limite de ~2000 caracteres)
    

---

## 2. `$_POST` — Dados de Formulários

✅ **Métodos e Boas Práticas para Usar $_POST:**

- `filter_input(INPUT_POST, 'campo', filtro)`
    
- `isset($_POST['campo'])`
    
- `htmlspecialchars()` (se for saída de dados)
    

---

📝 O que contém:

- Valores enviados via formulários com `method="POST"`

🔍 Exemplo Prático:

```php
// Formulário HTML:
// <form method="post" action="processa.php">
//   <input name="email">
//   <input name="senha" type="password">
// </form>

$email = $_POST['email'];
$senha = $_POST['senha']; // Criptografe antes de armazenar!
```

🛠 Boas Práticas:

```php
// Verificar se é uma requisição POST
if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $email = filter_input(INPUT_POST, 'email', FILTER_VALIDATE_EMAIL);
    $senha = $_POST['senha'];
    
    if (!$email) {
        die("E-mail inválido!");
    }
    
    // Processar os dados...
}
```

⚠️ Segurança:

- Sempre valide campos obrigatórios
    
- Use HTTPS para dados sensíveis
    
- Considere CSRF tokens para forms importantes
    

---

## 3. `$_REQUEST` — Combinação de Dados

✅ **Métodos e Boas Práticas para Usar $_REQUEST:**

- `isset($_REQUEST['campo'])`
    
- `htmlspecialchars()` (na saída)
    
- De preferência, usar `$_GET` ou `$_POST` explicitamente em projetos críticos
    

---

📝 O que contém:

- Mistura de `$_GET`, `$_POST` e `$_COOKIE` (nesta ordem)
    

🔍 Exemplo Prático:

```php
// URL: http://site.com/?lang=pt
// E cookie: preferencia=escuro

echo $_REQUEST['lang'];       // pt (de $_GET)
echo $_REQUEST['preferencia']; // escuro (de $_COOKIE)
```

⚠️ Cuidados:

- Ordem de precedência: GET > POST > COOKIE
    
- Evite usar quando possível – seja explícito com `$_GET` / `$_POST`
    
- Pode ser configurado no php.ini (`request_order`)
    

---

## 4. `$_SERVER` — Informações do Servidor

✅ **Métodos e Boas Práticas para Usar $_SERVER:**

- `isset($_SERVER['chave'])`
    
- `htmlspecialchars()` (principalmente em `PHP_SELF` ou `HTTP_HOST`)
    

---

📝 Principais Elementos:

```php
$_SERVER['PHP_SELF']        // Script atual (cuidado com XSS!)
$_SERVER['SERVER_NAME']     // Nome do servidor
$_SERVER['HTTP_HOST']       // Host do cabeçalho HTTP
$_SERVER['HTTP_USER_AGENT'] // Navegador do cliente
$_SERVER['REMOTE_ADDR']     // IP do cliente
$_SERVER['REQUEST_URI']     // URI solicitada
$_SERVER['REQUEST_METHOD']  // GET, POST, etc.
$_SERVER['QUERY_STRING']    // String de consulta
$_SERVER['HTTPS']           // Se está usando HTTPS
```

🔍 Exemplo Útil:

```php
// Redirecionar para HTTPS
if (empty($_SERVER['HTTPS'])) {
    header("Location: https://".$_SERVER['HTTP_HOST'].$_SERVER['REQUEST_URI']);
    exit();
}

// Detectar dispositivo móvel
$isMobile = preg_match(
    '/Android|iPhone|iPad|iPod|BlackBerry|IEMobile|Opera Mini/i', 
    $_SERVER['HTTP_USER_AGENT']
);
```

⚠️ Cuidados:

- Muitos valores podem ser manipulados pelo cliente
    
- Nunca use `PHP_SELF` diretamente em HTML sem sanitizar
    
- `HTTP_HOST` pode conter injeção se mal validado
    

---

## 5. `$_SESSION` — Variáveis de Sessão

✅ **Métodos e Boas Práticas para Usar $_SESSION:**

- `session_start()`
    
- `isset($_SESSION['campo'])`
    
- `session_regenerate_id(true)`
    
- `session_unset()` e `session_destroy()` para logout
    

---

📝 Funcionamento:

- Armazena dados persistentes entre requisições do mesmo usuário
    

🔍 Exemplo Prático:

```php
// Iniciar sessão (deve ser a primeira coisa no script)
session_start();

// Armazenar dados
$_SESSION['usuario'] = [
    'id' => 123,
    'nome' => 'João',
    'nivel' => 'admin'
];

// Acessar em outra página
echo "Bem-vindo, ".$_SESSION['usuario']['nome'];
```

🛠 Boas Práticas:

```php
// Configurações seguras
ini_set('session.cookie_httponly', 1);
ini_set('session.cookie_secure', 1); // Para HTTPS
ini_set('session.use_strict_mode', 1);

// Regenerar ID para prevenir fixation
session_regenerate_id(true);

// Limpar sessão
session_unset();
session_destroy();
```

⚠️ Segurança:

- Nunca armazene objetos complexos em sessão
    
- Implemente timeout de inatividade
    
- Regenerar IDs após login
    

---

## 6. `$_COOKIE` — Cookies HTTP

✅ **Métodos e Boas Práticas para Usar $_COOKIE:**

- `isset($_COOKIE['campo'])`
    
- `filter_input(INPUT_COOKIE, 'campo', filtro)`
    
- `json_encode()` e `json_decode()` para guardar múltiplos dados
    
- `setcookie()` para definir cookies corretamente
    

---

📝 Funcionamento:

- Armazena pequenos dados no navegador do cliente
    

🔍 Exemplo Prático:

```php
// Definir cookie
setcookie(
    'preferencias', 
    json_encode(['tema' => 'escuro', 'lang' => 'pt']),
    time() + (86400 * 30),
    "/", 
    ".seusite.com", 
    true,
    true
);

// Ler cookie
if (isset($_COOKIE['preferencias'])) {
    $prefs = json_decode($_COOKIE['preferencias'], true);
    echo $prefs['tema']; // escuro
}
```

🛠 Boas Práticas:

```php
// Cookies seguros
$options = [
    'expires' => time() + 3600,
    'path' => '/',
    'domain' => 'seusite.com',
    'secure' => true,
    'httponly' => true,
    'samesite' => 'Strict'
];
setcookie('seguro', 'valor', $options);
```

⚠️ Limitações:

- Limite de ~4KB por cookie
    
- Cliente pode modificar/desativar cookies
    
- Não armazene dados sensíveis
    

---

## 7. `$_FILES` — Upload de Arquivos

✅ **Métodos e Boas Práticas para Usar $_FILES:**

- `isset($_FILES['campo'])`
    
- `move_uploaded_file()`
    
- Verificar `$_FILES['campo']['error']`
    
- Validar `$_FILES['campo']['type']` e `$_FILES['campo']['size']`
    

---

📝 Estrutura:

```php
$_FILES['campo'] = [
    'name' => Nome original,
    'type' => Tipo MIME,
    'tmp_name' => Caminho temporário,
    'error' => Código de erro (0 = OK),
    'size' => Tamanho em bytes
]
```

🔍 Exemplo Completo:

```php
if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $arquivo = $_FILES['arquivo'];
    
    if ($arquivo['error'] !== UPLOAD_ERR_OK) {
        die("Erro no upload: ".$arquivo['error']);
    }
    
    $tiposPermitidos = ['image/jpeg', 'image/png'];
    if (!in_array($arquivo['type'], $tiposPermitidos)) {
        die("Tipo de arquivo não permitido");
    }
    
    if ($arquivo['size'] > 2 * 1024 * 1024) {
        die("Arquivo muito grande");
    }
    
    $destino = 'uploads/'.basename($arquivo['name']);
    if (move_uploaded_file($arquivo['tmp_name'], $destino)) {
        echo "Upload realizado com sucesso!";
    } else {
        die("Falha ao mover arquivo");
    }
}
```

🛠 Configurações Importantes no `php.ini`:

```ini
upload_max_filesize = 10M
post_max_size = 12M
max_file_uploads = 20
```

⚠️ Segurança:

- Sempre use `move_uploaded_file()` (protege contra fakes)
    
- Nunca confie em `type` ou `name` do cliente
    
- Considere renomear arquivos para evitar sobrescrever
    

---

## 8. `$_ENV` — Variáveis de Ambiente

✅ **Métodos e Boas Práticas para Usar $_ENV:**

- `isset($_ENV['VARIAVEL'])`
    
- Usar bibliotecas como `vlucas/phpdotenv`
    

---

📝 Funcionamento:

- Acessa variáveis definidas no ambiente do servidor.
    

🔍 Exemplo Prático:

```php
require 'vendor/autoload.php';
$dotenv = Dotenv\Dotenv::createImmutable(__DIR__);
$dotenv->load();

$dbHost = $_ENV['DB_HOST'];
$dbUser = $_ENV['DB_USER'];
```

🛠 Boas Práticas:

- Nunca versionar `.env`
    
- Definir valores padrão no código
    

---

## 9. `$GLOBALS` — Todas Variáveis Globais

✅ **Métodos e Boas Práticas para Usar $GLOBALS:**

- Acessar variáveis globais quando necessário
    
- Usar com extrema cautela para não gerar conflitos
    

---

📝 Funcionamento:

- Array associativo contendo todas variáveis no escopo global
    

🔍 Exemplo:

```php
$varGlobal = "valor";

function teste() {
    echo $GLOBALS['varGlobal']; 
    $GLOBALS['novaVar'] = "teste"; 
}

teste();
echo $novaVar; // teste
```

⚠️ Cuidados:

- Evite usar: prejudica manutenibilidade
    
- Pode gerar conflitos de nomes
    

---

Se quiser, eu também posso organizar esse material em um **PDF ultra formatado** ou uma **tabela interativa**, que tal? 🚀  
Quer que eu continue transformando esse material ainda mais visual? 🎯🎯