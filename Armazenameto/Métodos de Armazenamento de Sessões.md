[[Diretivas de Armazenamento em Sessões]]
# 🗄️ Métodos de Armazenamento de Sessões em [[PHP]]: Guia Detalhado

## 🔍 Visão Geral dos Métodos de Armazenamento

PHP oferece vários mecanismos para armazenar dados de sessão, cada um com características específicas de performance, segurança e escalabilidade. A escolha do método adequado depende do tamanho da aplicação, tráfego esperado e arquitetura do sistema.

## 1. Armazenamento em Arquivos (Padrão)

### 📌 Características
- **Método nativo** do PHP
- Armazena cada sessão como **arquivo separado** no servidor
- Local padrão: diretório temporário do sistema (`/tmp` no Linux)

### ⚙️ Configuração
```php
ini_set('session.save_handler', 'files');
ini_set('session.save_path', '/caminho/absoluto/para/sessoes');
```

### ✔️ Vantagens
- Simples de configurar e usar
- Não requer dependências externas
- Adequado para pequenas/médias aplicações

### ❌ Desvantagens
- Problemas de performance com muitas sessões
- Não escalável para múltiplos servidores
- Possíveis problemas de bloqueio de arquivo

### 🛠 Otimizações
```php
// Melhorar performance em sistemas Unix
ini_set('session.save_path', '5;/tmp/php_sessions');
// Onde 5 é o número de níveis de subdiretórios para distribuir os arquivos
```

## 2. Armazenamento em Banco de Dados Relacional

### 📌 Implementação Básica
```php
class DBSessionHandler implements SessionHandlerInterface {
    private $pdo;
    
    public function __construct(PDO $pdo) {
        $this->pdo = $pdo;
    }
    
    public function open($savePath, $sessionName) {
        return true;
    }
    
    public function close() {
        return true;
    }
    
    public function read($sessionId) {
        $stmt = $this->pdo->prepare("SELECT session_data FROM sessions WHERE session_id = ?");
        $stmt->execute([$sessionId]);
        return $stmt->fetchColumn() ?: '';
    }
    
    public function write($sessionId, $data) {
        $stmt = $this->pdo->prepare(
            "REPLACE INTO sessions (session_id, session_data, last_accessed) 
             VALUES (?, ?, ?)"
        );
        return $stmt->execute([$sessionId, $data, time()]);
    }
    
    public function destroy($sessionId) {
        $stmt = $this->pdo->prepare("DELETE FROM sessions WHERE session_id = ?");
        return $stmt->execute([$sessionId]);
    }
    
    public function gc($maxlifetime) {
        $stmt = $this->pdo->prepare(
            "DELETE FROM sessions WHERE last_accessed < ?"
        );
        return $stmt->execute([time() - $maxlifetime]);
    }
}

// Uso:
$pdo = new PDO('mysql:host=localhost;dbname=meubanco', 'usuario', 'senha');
$handler = new DBSessionHandler($pdo);
session_set_save_handler($handler, true);
session_start();
```

### ✔️ Vantagens
- Centralizado e acessível por múltiplos servidores
- Mais seguro que arquivos em sistemas compartilhados
- Permite consultas complexas sobre dados de sessão

### ❌ Desvantagens
- Mais lento que armazenamento em memória
- Requer manutenção do banco de dados
- Pode se tornar gargalo em alta escala

### 🛠 Estrutura Recomendada da Tabela
```sql
CREATE TABLE sessions (
    session_id VARCHAR(128) PRIMARY KEY,
    session_data TEXT NOT NULL,
    last_accessed INT(11) NOT NULL,
    user_agent VARCHAR(255),
    ip_address VARCHAR(45)
) ENGINE=InnoDB;

CREATE INDEX idx_last_accessed ON sessions(last_accessed);
```

## 3. Armazenamento em Memória (Redis/Memcached)

### 📌 Configuração com Redis
```php
ini_set('session.save_handler', 'redis');
ini_set('session.save_path', 'tcp://127.0.0.1:6379?auth=senharedis&timeout=2.5');
```

### 📌 Configuração com Memcached
```php
ini_set('session.save_handler', 'memcached');
ini_set('session.save_path', 'localhost:11211?persistent=1&weight=1');
```

### ✔️ Vantagens
- Extremamente rápido (microsegundos de acesso)
- Escalável horizontalmente
- Suporte a TTL automático
- Ideal para clusters

### ❌ Desvantagens
- Requer serviço adicional
- Dados voláteis (podem ser perdidos)
- Configuração mais complexa

### 🛠 Boas Práticas para Redis
```php
// Configuração avançada para Redis
ini_set('session.save_path', 
    'tcp://redis1:6379?auth=senha&weight=1&timeout=2.5&persistent=1&prefix=PHPSESSID:,' .
    'tcp://redis2:6379?auth=senha&weight=2&timeout=2.5&persistent=1&prefix=PHPSESSID:'
);
```

## 4. Armazenamento em Sistemas NoSQL

### 📌 Exemplo com MongoDB
```php
class MongoSessionHandler implements SessionHandlerInterface {
    private $mongo;
    private $collection;
    
    public function __construct(MongoDB\Client $mongo, $dbName, $collectionName) {
        $this->mongo = $mongo;
        $this->collection = $mongo->selectCollection($dbName, $collectionName);
    }
    
    // Implementar métodos da interface...
}

// Uso:
$mongo = new MongoDB\Client('mongodb://localhost:27017');
$handler = new MongoSessionHandler($mongo, 'sessions_db', 'php_sessions');
session_set_save_handler($handler, true);
session_start();
```

### ✔️ Vantagens
- Escalabilidade horizontal
- Flexibilidade de schema
- Performance em leituras/escritas

### ❌ Desvantagens
- Consistência eventual (em configurações distribuídas)
- Curva de aprendizado mais acentuada

## 5. Armazenamento Personalizado

### 📌 Exemplo com API REST
```php
class APISessionHandler implements SessionHandlerInterface {
    private $apiEndpoint;
    
    public function __construct($apiEndpoint) {
        $this->apiEndpoint = $apiEndpoint;
    }
    
    public function read($sessionId) {
        $response = file_get_contents($this->apiEndpoint . "?session_id=$sessionId");
        return json_decode($response, true)['data'] ?? '';
    }
    
    // Implementar outros métodos...
}
```

## 📊 Comparação de Desempenho

| Método          | Latência | Escalabilidade | Persistência | Complexidade |
|-----------------|----------|----------------|--------------|--------------|
| Arquivos        | 5-10ms   | Baixa          | Alta         | Baixa        |
| Banco de Dados  | 10-50ms  | Média-Alta     | Alta         | Média        |
| Redis           | <1ms     | Alta           | Configurável | Média        |
| Memcached       | <1ms     | Alta           | Não          | Média        |
| MongoDB         | 2-5ms    | Alta           | Alta         | Alta         |

## 🔐 Considerações de Segurança

Para qualquer método de armazenamento:

1. **Criptografe** dados sensíveis antes de armazenar
   ```php
   $_SESSION['dados_sensiveis'] = openssl_encrypt($dados, 'aes-256-cbc', $chave);
   ```

2. Implemente **rotatividade de IDs** de sessão
   ```php
   session_start();
   if (rand(1, 100) <= 10) { // 10% de chance a cada requisição
       session_regenerate_id(true);
   }
   ```

3. **Valide** e **sanitize** todos os dados da sessão

## 🛠 Técnicas Avançadas

### Sessões Distribuídas com Consistência
```php
// Implementação com "read-your-writes"
class ConsistentSessionHandler extends SessionHandler {
    private $cache = [];
    
    public function read($id) {
        if (isset($this->cache[$id])) {
            return $this->cache[$id];
        }
        $data = parent::read($id);
        $this->cache[$id] = $data;
        return $data;
    }
    
    public function write($id, $data) {
        $this->cache[$id] = $data;
        return parent::write($id, $data);
    }
}
```

### Sessões com Replicação
```php
// Configuração para replicação em múltiplos backends
ini_set('session.save_handler', 'memcached');
ini_set('session.save_path', 
    'server1:11211,server2:11211,server3:11211?persistent=1&weight=1'
);
```

## 🏁 Conclusão: Escolhendo o Método Adequado

1. **Pequenos projetos**: Use o padrão (arquivos) com otimizações
2. **Médio porte**: Banco de dados relacional com boas índices
3. **Alta performance**: Redis para aplicações críticas
4. **Sistemas distribuídos**: Memcached ou Redis cluster
5. **Arquiteturas complexas**: Combinação de métodos (cache + persistência)

Lembre-se: **Teste** sempre o método escolhido sob carga real antes de implementar em produção. Monitore o desempenho e ajuste as configurações conforme necessário.