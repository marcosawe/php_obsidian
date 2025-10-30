# 🛡️ O Que Deve e Não Deve Ser Armazenado em Sessões [[PHP]]

## ✅ **O Que DEVE Ser Armazenado em Sessões**

### 1. **Dados de Autenticação**
- ID do usuário (nunca a senha)
- Nível de acesso/permissões
- Token de sessão (não o token original de autenticação)
- Tempo de expiração da sessão

```php
$_SESSION['auth'] = [
    'user_id' => 12345,
    'role' => 'admin',
    'expires' => time() + 3600 // Expira em 1 hora
];
```

### 2. **Preferências do Usuário**
- Configuração de tema (claro/escuro)
- Idioma selecionado
- Configurações de exibição

```php
$_SESSION['preferences'] = [
    'theme' => 'dark',
    'language' => 'pt-BR',
    'items_per_page' => 25
];
```

### 3. **Estado da Aplicação**
- Última página visitada
- Filtros aplicados (em listagens)
- Progresso em formulários multi-etapa

```php
$_SESSION['navigation'] = [
    'last_page' => '/produtos',
    'applied_filters' => ['category' => 'eletronicos', 'price' => '100-500']
];
```

### 4. **[[Tokens CSRF]]**
- Tokens únicos para proteção contra ataques

```php
$_SESSION['csrf_token'] = bin2hex(random_bytes(32));
```

### 5. **Dados Temporários de Transação**
- ID de transação em andamento
- Itens do carrinho de compras (com limites)

```php
$_SESSION['cart'] = [
    'transaction_id' => 'TXN_'.uniqid(),
    'items' => [
        ['product_id' => 101, 'quantity' => 2],
        ['product_id' => 205, 'quantity' => 1]
    ]
];
```

## ❌ **O Que NÃO DEVE Ser Armazenado em Sessões**

### 1. **Dados Sensíveis**
- Senhas (mesmo criptografadas)
- Números de cartão de crédito
- Documentos pessoais (CPF, RG)
- Tokens de acesso originais (use apenas tokens de sessão)

### 2. **Grandes Conjuntos de Dados**
- Listas completas de produtos
- Conteúdo de páginas inteiras
- Resultados de consultas extensas

### 3. **Objetos Complexos**
- Conexões de banco de dados
- Recursos de arquivos abertos
- Instâncias de classes complexas

### 4. **Dados que Devem Persistir**
- Informações do perfil do usuário (armazene no banco)
- Histórico permanente de atividades
- Configurações de conta que devem sobreviver à sessão

### 5. **Dados de Múltiplos Usuários**
- Informações compartilhadas entre usuários
- Dados de aplicação global (use cache ou banco)

## ⚠️ **Casos Limítrofes (Use com Cuidado)**

### 1. **Dados de Paginação/Filtro**
```php
// Pode ser útil, mas:
// - Limite o escopo temporal
// - Não armazene filtros muito complexos
$_SESSION['search_filters'] = [
    'query' => 'smartphone',
    'page' => 3,
    'sort' => 'price_asc'
];
```

### 2. **Uploads Temporários**
```php
// Armazene apenas metadados, não o conteúdo do arquivo
$_SESSION['file_uploads'] = [
    'user_avatar' => [
        'temp_path' => '/tmp/xyz123',
        'original_name' => 'foto_perfil.jpg',
        'size' => 102400
    ]
];
```

## 🔐 **Boas Práticas para Armazenamento Seguro**

1. **Minimização de Dados**
   ```php
   // Em vez de:
   $_SESSION['user'] = $userObject;
   
   // Prefira:
   $_SESSION['user'] = [
       'id' => $userObject->id,
       'username' => $userObject->username
   ];
   ```

2. **Limpeza Regular**
   ```php
   // Remova dados não mais necessários
   unset($_SESSION['wizard_step_1_data']); 
   ```

3. **Serialização Segura**
   ```php
   // Para objetos simples:
   $_SESSION['preferences'] = serialize($preferences);
   // Desserializar com cuidado:
   $prefs = unserialize($_SESSION['preferences'], ['allowed_classes' => false]);
   ```

4. **Segmentação por Contexto**
   ```php
   // Organize por módulos:
   $_SESSION['checkout'] = [...];
   $_SESSION['account'] = [...];
   $_SESSION['ui'] = [...];
   ```

5. **Validação de Dados**
   ```php
   // Sempre valide ao recuperar
   $userId = isset($_SESSION['auth']['user_id']) ? (int)$_SESSION['auth']['user_id'] : 0;
   ```

## 📊 **Tabela de Decisão: Armazenar ou Não?**

| Tipo de Dado                | Armazenar? | Alternativa Recomendada       |
|-----------------------------|------------|-------------------------------|
| ID de usuário               | ✅ Sim     | -                             |
| Senha                       | ❌ Não     | Banco de dados (hash)         |
| Preferências de UI          | ✅ Sim     | -                             |
| Carrinho de compras         | ✅ Sim*    | *Limitado a ~20 itens         |
| Histórico de navegação      | ✅ Sim     | Manter apenas últimos 5-10    |
| Dados de pagamento          | ❌ Não     | Processamento imediato        |
| Resultados de busca         | ❌ Não     | Cache ou reprocessar          |
| Tokens CSRF                 | ✅ Sim     | -                             |
| Conexão de banco            | ❌ Não     | Recriar a cada requisição     |
| Upload de arquivos          | ❌ Não     | Armazenar no sistema de arquivos |

## 🏁 **Conclusão: Princípios Fundamentais**

1. **Princípio da Mínima Exposição**: Armazene apenas o estritamente necessário
2. **Temporariedade**: Lembre-se que sessões são efêmeras
3. **Segurança em Primeiro Lugar**: Nunca confie cegamente nos dados da sessão
4. **Performance**: Mantenha as sessões leves para rápida serialização
5. **Escalabilidade**: Projete pensando em ambientes distribuídos

Seguindo essas diretrizes, você garantirá que suas sessões PHP sejam seguras, eficientes e adequadas às necessidades da sua