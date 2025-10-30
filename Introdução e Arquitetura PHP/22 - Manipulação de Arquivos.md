# 🧰 Guia Completo de Manipulação de Arquivos em PHP

Manipulação de arquivos em **PHP** é uma funcionalidade poderosa que permite **ler, escrever, criar, excluir, mover, renomear, fazer upload e download de arquivos**, além de interagir com diretórios. Abaixo está um guia completo dividido por seções.

---

## 📁 1. **Abrir Arquivos**

```php
$arquivo = fopen("exemplo.txt", "r"); // "r" = leitura
```

### Modos de abertura:

|Modo|Descrição|
|---|---|
|`r`|Leitura|
|`w`|Escrita (apaga conteúdo anterior)|
|`a`|Escrita (adiciona ao final)|
|`x`|Cria novo arquivo para escrita (falha se já existir)|
|`r+`|Leitura e escrita|
|`w+`|Leitura e escrita (apaga o conteúdo)|
|`a+`|Leitura e escrita (adiciona ao final)|

---

## 📄 2. **Ler Arquivos**

### Linha por linha:

```php
while (($linha = fgets($arquivo)) !== false) {
    echo $linha;
}
```

### Todo o conteúdo:

```php
$conteudo = file_get_contents("exemplo.txt");
echo $conteudo;
```

---

## ✍️ 3. **Escrever em Arquivos**

### Substituindo o conteúdo:

```php
$arquivo = fopen("exemplo.txt", "w");
fwrite($arquivo, "Nova linha de texto.");
fclose($arquivo);
```

### Adicionando conteúdo:

```php
$arquivo = fopen("exemplo.txt", "a");
fwrite($arquivo, "Conteúdo adicional.");
fclose($arquivo);
```

---

## ❌ 4. **Fechar Arquivo**

```php
fclose($arquivo);
```

---

## 🧾 5. **Verificar e Criar Arquivos**

```php
if (file_exists("exemplo.txt")) {
    echo "Arquivo encontrado!";
}

touch("novo.txt"); // Cria um novo arquivo vazio
```

---

## 🗑️ 6. **Excluir, Renomear, Mover e Copiar Arquivos**

```php
unlink("exemplo.txt");                             // Excluir
rename("arquivo.txt", "renomeado.txt");            // Renomear/mover
copy("arquivo.txt", "copia.txt");                  // Copiar
```

---

## 📂 7. **Diretórios**

```php
mkdir("nova_pasta");               // Criar pasta
rmdir("nova_pasta");              // Remover pasta vazia
$arquivos = scandir("pasta");     // Listar arquivos
```

---

## 📤 8. **Upload de Arquivos**

### HTML:

```html
<form action="upload.php" method="post" enctype="multipart/form-data">
  <input type="file" name="arquivo">
  <input type="submit" value="Enviar">
</form>
```

### PHP:

```php
$arquivo = $_FILES['arquivo'];
move_uploaded_file($arquivo['tmp_name'], 'uploads/' . $arquivo['name']);
```

---

## 📎 9. **Download de Arquivos**

```php
$file = "exemplo.txt";
header('Content-Description: File Transfer');
header('Content-Type: application/octet-stream');
header('Content-Disposition: attachment; filename="' . basename($file) . '"');
readfile($file);
exit;
```

---

## 🧪 10. **Manipulação com SPL (Standard PHP Library)**

```php
$arquivo = new SplFileObject("exemplo.txt");
foreach ($arquivo as $linha) {
    echo $linha;
}
```

---

## 🛡️ 11. **Boas Práticas**

- Verifique se o arquivo existe antes de manipulá-lo.
    
- Sempre use `fclose()` após leitura ou escrita.
    
- Tenha cuidado com permissões e segurança.
    
- Valide e sanitize nomes de arquivos (especialmente uploads).
    
- Evite sobrescrever arquivos desnecessariamente.
    

---

Se quiser, posso montar um projeto PHP de exemplo que implemente **leitura, escrita e upload de arquivos** na prática. Quer seguir por esse caminho?