# 📂 **Manipulação de Diretórios no PHP — Guia Completo**

---

# 🧠 **O que é manipulação de diretórios?**

Em PHP, manipular diretórios significa **criar**, **listar**, **navegar**, **renomear**, **excluir** ou **alterar** diretórios (pastas) dentro do sistema de arquivos.

Assim como os arquivos, os diretórios também precisam ser tratados com cuidado, principalmente em aplicações que fazem **uploads**, **gerenciam documentos** ou **criam estruturas dinâmicas**.

---

# 📜 **Funções de Manipulação de Diretórios em PHP**

---

## 1. `mkdir()`

- **Cria um novo diretório**.
    

### Sintaxe:

```php
mkdir(string $caminho, int $permissoes = 0777, bool $recursivo = false, resource $context = ?)
```

- `$caminho`: Caminho do diretório a ser criado.
    
- `$permissoes`: Permissão do diretório (padrão 0777).
    
- `$recursivo`: `true` para criar subdiretórios automaticamente.
    

### Exemplo:

```php
mkdir('nova_pasta'); // Cria 'nova_pasta' no diretório atual
mkdir('nova_pasta/subpasta', 0777, true); // Cria subpasta recursivamente
```

---

## 2. `rmdir()`

- **Remove um diretório vazio**.
    

### Sintaxe:

```php
rmdir(string $caminho)
```

### Exemplo:

```php
rmdir('nova_pasta'); // Remove 'nova_pasta' (deve estar vazia)
```

> ⚠️ Não remove diretórios que contenham arquivos ou subpastas.

---

## 3. `chdir()`

- **Muda o diretório atual** do script.
    

### Sintaxe:

```php
chdir(string $diretorio)
```

### Exemplo:

```php
chdir('nova_pasta'); // Agora o diretório atual é 'nova_pasta'
echo getcwd(); // Exibe o caminho atual
```

---

## 4. `getcwd()`

- **Obtém o diretório atual** do script.
    

### Sintaxe:

```php
getcwd(): string
```

### Exemplo:

```php
echo getcwd(); // /var/www/html
```

---

## 5. `opendir()`

- **Abre um diretório** para leitura.
    

### Sintaxe:

```php
opendir(string $diretorio)
```

### Exemplo:

```php
$dir = opendir('uploads/');
```

---

## 6. `readdir()`

- **Lê a próxima entrada** (arquivo ou pasta) dentro de um diretório aberto.
    

### Sintaxe:

```php
readdir(resource $dir)
```

### Exemplo:

```php
while (($entrada = readdir($dir)) !== false) {
    echo "Arquivo/Pasta: $entrada\n";
}
```

---

## 7. `rewinddir()`

- **Retorna o ponteiro** para o começo do diretório aberto.
    

### Sintaxe:

```php
rewinddir(resource $dir)
```

### Exemplo:

```php
rewinddir($dir); // Recomeça a leitura
```

---

## 8. `closedir()`

- **Fecha o diretório** aberto por `opendir()`.
    

### Sintaxe:

```php
closedir(resource $dir)
```

### Exemplo:

```php
closedir($dir);
```

---

## 9. `scandir()`

- **Lista todos os arquivos e pastas** de um diretório em um **array**.
    

### Sintaxe:

```php
scandir(string $diretorio, int $ordem = SCANDIR_SORT_ASCENDING, ?resource $context = null): array
```

- `SCANDIR_SORT_ASCENDING` (padrão): Ordena do menor para o maior.
    
- `SCANDIR_SORT_DESCENDING`: Ordena do maior para o menor.
    
- `SCANDIR_SORT_NONE`: Sem ordenação.
    

### Exemplo:

```php
$itens = scandir('uploads/');
print_r($itens);
```

---

## 10. `is_dir()`

- **Verifica se um caminho é um diretório**.
    

### Sintaxe:

```php
is_dir(string $caminho): bool
```

### Exemplo:

```php
if (is_dir('uploads/')) {
    echo "É um diretório!";
}
```

---

## 11. `dirname()`

- **Retorna o diretório-pai** de um caminho de arquivo ou pasta.
    

### Sintaxe:

```php
dirname(string $caminho): string
```

### Exemplo:

```php
echo dirname('/var/www/html/index.php'); // Saída: /var/www/html
```

---

# 📦 **Resumo Visual: Funções para Diretórios**

|Função|O que faz|
|:--|:--|
|`mkdir()`|Cria uma nova pasta|
|`rmdir()`|Remove uma pasta vazia|
|`chdir()`|Muda o diretório atual|
|`getcwd()`|Obtém o diretório atual|
|`opendir()`|Abre um diretório para leitura|
|`readdir()`|Lê um item de dentro do diretório|
|`rewinddir()`|Reinicia a leitura do diretório|
|`closedir()`|Fecha o diretório|
|`scandir()`|Lista todos arquivos e pastas|
|`is_dir()`|Verifica se é um diretório|
|`dirname()`|Obtém o caminho pai|

---

# 🛡️ **Boas Práticas com Diretórios em PHP**

|Boas práticas|Explicação|
|:--|:--|
|Sempre verificar com `is_dir()` antes de operar|Evita erros de caminho|
|Tratar permissões com atenção (`chmod`)|Impede falhas de criação/remoção|
|Nunca confiar diretamente em nomes de diretórios recebidos de usuários|Sanitizar entradas|
|Fechar diretórios (`closedir()`) após usar|Libera recursos|
|Usar `scandir()` para ler listas simples|Mais fácil e seguro que `opendir` + `readdir`|

---

# ✅ **Conclusão**

As funções de diretórios do PHP permitem **gerenciar dinamicamente** as pastas de um sistema:

- Criar, remover e navegar entre pastas
    
- Listar conteúdos para exibir uploads, downloads, relatórios
    
- Validar estruturas de diretórios
    
- Fazer uploads organizados e seguros
    

Dominar a manipulação de diretórios é essencial em **aplicações PHP modernas**!

---

Se quiser, posso também montar:

- 🧠 **Mapa mental visual** de funções de diretórios
    
- 💻 **Exemplo prático** de sistema que lista e manipula diretórios dinamicamente
    
- 📜 **PDF resumido e estilizado** para estudo
    

Quer que eu crie também? 🚀😄  
(E se quiser, podemos montar um mini-projetinho juntos de "Gerenciador de Pastas PHP"!)