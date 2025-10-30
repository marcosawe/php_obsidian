# 🌐 **$_GET em [[PHP]] - Guia Completo**

---

## ✅ **O que é `$_GET`?**

- **`$_GET`** é uma superglobal que armazena dados enviados pela **URL** usando o **método GET**.
    
- Ela **lê os parâmetros da Query String** da URL, que são **visíveis e acessíveis pelo usuário**.
    
- Os dados **não são seguros por padrão**, porque podem ser facilmente manipulados.
    

---

## 🧠 **Como Funciona?**

Quando você acessa uma URL assim:

```
http://seusite.com/pagina.php?nome=Joao&idade=25
```

Você pode acessar os parâmetros assim:

```php
echo $_GET['nome'];  // Saída: Joao
echo $_GET['idade']; // Saída: 25
```

---

## 📝 **Sintaxe**

```php
$_GET['nome_do_parametro']
```

---

## 💻 **Exemplo Básico**

### URL de Acesso

```
http://seusite.com/contato.php?assunto=Suporte&mensagem=Preciso+de+ajuda
```

### Código PHP

```php
<?php
echo "Assunto: " . $_GET['assunto'] . "<br>";
echo "Mensagem: " . $_GET['mensagem'];
?>
```

---

## ✅ **Criando Links com Parâmetros GET**

```php
<a href="pagina.php?produto=camiseta&cor=azul">Ver Produto</a>
```

### Código em pagina.php

```php
<?php
echo "Produto: " . $_GET['produto'];
echo " - Cor: " . $_GET['cor'];
?>
```

---

## 🛡️ **Boas Práticas**

### 🎯 **1. Sempre Validar e Sanitizar Dados**

```php
<?php
$nome = filter_input(INPUT_GET, 'nome', FILTER_SANITIZE_STRING);
$idade = filter_input(INPUT_GET, 'idade', FILTER_VALIDATE_INT);

if ($idade === false) {
    echo "Idade inválida!";
} else {
    echo "Nome: $nome, Idade: $idade";
}
?>
```

---

### 🎯 **2. Verificar se o Parâmetro Existe**

```php
<?php
if (isset($_GET['produto'])) {
    echo "Produto selecionado: " . htmlspecialchars($_GET['produto']);
} else {
    echo "Nenhum produto selecionado.";
}
?>
```

---

## ⚠️ **Riscos e Cuidados**

|Risco|Como Prevenir|
|---|---|
|**Injeção de Código HTML/JS (XSS)**|Use `htmlspecialchars()` ao exibir valores recebidos pelo GET.|
|**SQL Injection**|Nunca passe o valor diretamente em SQL, use Prepared Statements.|
|**Manipulação de URL pelo Usuário**|Nunca confie em dados GET sem validação.|
|**Exposição de Dados Sensíveis**|Nunca passe informações confidenciais na URL (ex: senha, tokens, chaves).|
|**Limite de Tamanho**|URLs geralmente têm um limite de cerca de **2000 caracteres**.|

---

## 📊 **Diferença Entre GET e POST**

|Critério|GET|POST|
|---|---|---|
|Envio de dados|Via URL|Via corpo da requisição HTTP|
|Visibilidade|Visível na barra de endereço|Invisível (não aparece na URL)|
|Limite de Tamanho|Limitado pelo navegador/servidor (~2000 caracteres)|Muito maior (configurável)|
|Uso Comum|Busca, filtros, navegação, parâmetros|Login, formulários, dados sensíveis|

---

## 🛠️ **Exemplo Real: Filtro em uma Lista**

### URL de Filtro

```
http://site.com/produtos.php?categoria=roupas&ordem=preco
```

### Código em produtos.php

```php
<?php
$categoria = filter_input(INPUT_GET, 'categoria', FILTER_SANITIZE_STRING);
$ordem = filter_input(INPUT_GET, 'ordem', FILTER_SANITIZE_STRING);

echo "Filtrando por categoria: " . htmlspecialchars($categoria);
echo " - Ordenando por: " . htmlspecialchars($ordem);
?>
```

---

## 🧠 **Dicas de Segurança Reforçadas**

- **Nunca confie em dados GET sem validar**.
    
- **Escape sempre** o conteúdo exibido usando `htmlspecialchars()`.
    
- **Prefira POST** para **dados sensíveis**.
    
- **Evite expor IDs ou informações críticas na URL**.
    

---

## ✅ **Resumo Rápido**

|Função|Descrição|
|---|---|
|`$_GET['chave']`|Acessa o valor de um parâmetro da URL|
|`filter_input()`|Valida e sanitiza dados recebidos|
|`isset()`|Verifica se um parâmetro existe|
|`htmlspecialchars()`|Protege contra XSS ao exibir valores|

---

## 🏆 **Conclusão**

- **$_GET** é perfeito para:
    
    - Navegação por links
        
    - Filtros em sistemas
        
    - Busca e listagem
        
    - URLs compartilháveis
        
- **Mas nunca**:
    
    - Use para dados confidenciais
        
    - Deixe de validar e sanitizar
        

---