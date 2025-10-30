📂 **Guia Completo de Manipulação de Arquivos com `$_FILES` em [[PHP]]**

---

## ✅ O que é `$_FILES`?

- **`$_FILES`** é uma **superglobal em PHP** que fornece acesso aos **arquivos enviados** por um formulário HTML usando o atributo **`enctype="multipart/form-data"`**.
    
- Armazena as **informações temporárias do arquivo** durante o upload.
    

---

## 🧠 **Como Funciona?**

1. O usuário **envia um arquivo** via formulário.
    
2. O PHP armazena o arquivo em um **diretório temporário** no servidor.
    
3. O **array `$_FILES`** guarda as informações do arquivo para que você decida **aceitar, mover, validar ou descartar**.
    

---

## 📝 **Estrutura de `$_FILES`**

```php
$_FILES['campo'] = [
    'name' => 'nome_original.jpg',       // Nome original do arquivo
    'type' => 'image/jpeg',              // Tipo MIME
    'tmp_name' => '/tmp/php12345',       // Caminho temporário
    'error' => 0,                        // Código de erro (0 = OK)
    'size' => 123456                     // Tamanho em bytes
];
```

---

## ✅ **HTML Necessário para Envio de Arquivos**

```html
<form action="upload.php" method="POST" enctype="multipart/form-data">
    <input type="file" name="arquivo">
    <button type="submit">Enviar</button>
</form>
```

---

## 🧑‍💻 **Exemplo Básico de Upload**

```php
<?php
if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $arquivo = $_FILES['arquivo'];

    if ($arquivo['error'] === UPLOAD_ERR_OK) {
        $destino = 'uploads/' . basename($arquivo['name']);
        if (move_uploaded_file($arquivo['tmp_name'], $destino)) {
            echo "Arquivo enviado com sucesso!";
        } else {
            echo "Erro ao mover o arquivo.";
        }
    } else {
        echo "Erro no upload: " . $arquivo['error'];
    }
}
?>
```

---

## 🛠️ **Validação de Tipo e Tamanho**

```php
<?php
$permitidos = ['image/jpeg', 'image/png'];
$tamanhoMaximo = 2 * 1024 * 1024; // 2MB

if (in_array($_FILES['arquivo']['type'], $permitidos) &&
    $_FILES['arquivo']['size'] <= $tamanhoMaximo) {
    
    move_uploaded_file($_FILES['arquivo']['tmp_name'], 'uploads/' . basename($_FILES['arquivo']['name']));
    echo "Upload realizado com sucesso!";
} else {
    echo "Arquivo inválido ou muito grande!";
}
?>
```

---

## 📊 **Códigos de Erro Possíveis (`$_FILES['campo']['error']`)**

|Código|Descrição|
|---|---|
|0|**UPLOAD_ERR_OK** - Upload realizado com sucesso|
|1|**UPLOAD_ERR_INI_SIZE** - Excede o `upload_max_filesize` do php.ini|
|2|**UPLOAD_ERR_FORM_SIZE** - Excede o `MAX_FILE_SIZE` do HTML|
|3|**UPLOAD_ERR_PARTIAL** - Envio incompleto|
|4|**UPLOAD_ERR_NO_FILE** - Nenhum arquivo enviado|
|6|**UPLOAD_ERR_NO_TMP_DIR** - Pasta temporária ausente|
|7|**UPLOAD_ERR_CANT_WRITE** - Falha ao gravar em disco|
|8|**UPLOAD_ERR_EXTENSION** - Upload bloqueado por extensão PHP|

---

## 🛡️ **Regras de Segurança Essenciais**

1. **Valide o tipo MIME** usando `$_FILES['type']` **e** `pathinfo()`.
    
2. **Valide o tamanho** com `$_FILES['size']`.
    
3. **Evite confiar no nome original** — renomeie o arquivo.
    
4. **Use `move_uploaded_file()`** (confirma que o arquivo veio do PHP e não foi falsificado).
    
5. **Restrinja diretórios** — não armazene em pastas públicas sem controle.
    
6. **Evite arquivos executáveis** (.php, .exe, .sh, etc.).
    

---

## ⚠️ **Erros Comuns e Como Evitar**

|Erro|Como Resolver|
|---|---|
|Arquivo não enviado|Verifique se o formulário tem `enctype="multipart/form-data"`|
|Excesso de tamanho|Ajuste `upload_max_filesize` e `post_max_size` no php.ini|
|Nome do arquivo malicioso|Sempre **renomeie** ou **valide**|
|Pasta de destino ausente|Crie a pasta `uploads/` com permissões corretas|
|Não usar `move_uploaded_file()`|Sempre use para garantir segurança|

---

## ⚙️ **Configurações no php.ini**

|Configuração|O que faz|Exemplo|
|---|---|---|
|`file_uploads`|Ativa uploads|`On`|
|`upload_max_filesize`|Tamanho máximo por arquivo|`10M`|
|`post_max_size`|Tamanho máximo do POST inteiro|`12M`|
|`max_file_uploads`|Máximo de arquivos por requisição|`20`|

---

## 🚀 **Exemplo Avançado: Upload de Vários Arquivos**

### HTML

```html
<form action="multi_upload.php" method="POST" enctype="multipart/form-data">
    <input type="file" name="arquivos[]" multiple>
    <button type="submit">Enviar</button>
</form>
```

### PHP

```php
<?php
foreach ($_FILES['arquivos']['name'] as $key => $nome) {
    $tmp = $_FILES['arquivos']['tmp_name'][$key];
    if (move_uploaded_file($tmp, 'uploads/' . basename($nome))) {
        echo "Arquivo $nome enviado com sucesso!<br>";
    }
}
?>
```

---

## ✅ **Resumo Rápido**

|Função/Elemento|O que Faz|
|---|---|
|`$_FILES['campo']`|Acessa o array de informações do arquivo|
|`move_uploaded_file()`|Move o arquivo do tmp para o destino definitivo|
|`$_FILES['campo']['error']`|Código de status do upload|
|`$_FILES['campo']['size']`|Tamanho do arquivo|
|`$_FILES['campo']['type']`|Tipo MIME declarado pelo navegador|
|`$_FILES['campo']['name']`|Nome original do arquivo|

---

## 🏆 **Conclusão**

O **`$_FILES`** é uma ferramenta robusta para **gerenciar uploads de arquivos** em PHP.

> ✅ Sempre use **validação, renomeação, e verificação de segurança**.

Se quiser, posso:

- 💻 Criar um **sistema completo de upload e listagem de arquivos**.
    
- 📄 Montar um **documento em PDF com este conteúdo**.
    
- 🚀 Preparar **um projeto pronto para produção**.
    

Quer que eu faça alguma dessas opções? 😎📂