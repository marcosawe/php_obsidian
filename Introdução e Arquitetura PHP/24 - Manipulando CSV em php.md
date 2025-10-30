# 📝 **Tudo Sobre Manipulação de CSV em [[PHP]]**

## ✅ **O que é um CSV?**

**CSV** (Comma-Separated Values) é um formato **simples e leve** de tabela **baseada em texto**, onde os **valores são separados por vírgulas** (ou outro delimitador, como ponto e vírgula).  
Exemplo de conteúdo CSV:

```
id,nome,email
1,Joao,joao@email.com
2,Maria,maria@email.com
```

---

# 📚 **Funções Nativas do PHP para CSV**

|Função|O que faz|
|---|---|
|`fgetcsv()`|Lê uma linha de um arquivo CSV como um array|
|`fputcsv()`|Escreve um array como uma linha CSV em um arquivo|
|`fopen()` / `fclose()`|Abre/Fecha arquivos|
|`file()` / `file_get_contents()`|Lê arquivos inteiros em arrays ou strings|

---

## ✅ **Leitura de CSV com `fgetcsv()`**

### 🧑‍💻 **Exemplo Completo de Leitura**

```php
<?php
$arquivo = fopen('usuarios.csv', 'r');

if ($arquivo) {
    while (($linha = fgetcsv($arquivo, 1000, ",")) !== false) {
        print_r($linha);
    }
    fclose($arquivo);
}
?>
```

**Explicação:**

- **`fgetcsv()`** lê cada linha e transforma em **array**.
    
- O **delimitador** é `,` (padrão CSV).
    

---

## ✅ **Escrita em CSV com `fputcsv()`**

### 🧑‍💻 **Exemplo Completo de Escrita**

```php
<?php
$dados = [
    ["id", "nome", "email"],
    [1, "Joao", "joao@email.com"],
    [2, "Maria", "maria@email.com"],
];

$arquivo = fopen('exportacao.csv', 'w');

foreach ($dados as $linha) {
    fputcsv($arquivo, $linha);
}

fclose($arquivo);
?>
```

---

## ✅ **Exportação para Download Direto no Navegador**

### 🧑‍💻 **Gerar CSV para Download**

```php
<?php
header('Content-Type: text/csv');
header('Content-Disposition: attachment;filename="usuarios.csv"');

$saida = fopen('php://output', 'w');
fputcsv($saida, ['id', 'nome', 'email']);
fputcsv($saida, [1, 'Joao', 'joao@email.com']);
fputcsv($saida, [2, 'Maria', 'maria@email.com']);
fclose($saida);
?>
```

**Resultado:** o navegador baixa o arquivo CSV diretamente.

---

## ✅ **Leitura Personalizada com Ponto e Vírgula (;)**

Se o arquivo CSV usar ponto e vírgula como separador:

```php
<?php
$arquivo = fopen('usuarios.csv', 'r');

while (($linha = fgetcsv($arquivo, 1000, ";")) !== false) {
    print_r($linha);
}

fclose($arquivo);
?>
```

---

## ✅ **Lendo CSV para Associar Chaves (Cabeçalhos)**

```php
<?php
$arquivo = fopen('usuarios.csv', 'r');

$cabecalho = fgetcsv($arquivo); // Lê a primeira linha como cabeçalho

while (($linha = fgetcsv($arquivo)) !== false) {
    $registro = array_combine($cabecalho, $linha); // Associa cabeçalhos aos valores
    print_r($registro);
}

fclose($arquivo);
?>
```

---

## ✅ **Tratamento de Caracteres Especiais e Codificação**

Ao lidar com caracteres acentuados (UTF-8):

```php
<?php
$arquivo = fopen('usuarios.csv', 'r');
while (($linha = fgetcsv($arquivo, 0, ",")) !== false) {
    $linha = array_map('utf8_encode', $linha);
    print_r($linha);
}
fclose($arquivo);
?>
```

---

## ✅ **Validação de Dados Durante Leitura**

```php
<?php
$arquivo = fopen('usuarios.csv', 'r');
$cabecalho = fgetcsv($arquivo);

while (($linha = fgetcsv($arquivo)) !== false) {
    $registro = array_combine($cabecalho, $linha);

    if (filter_var($registro['email'], FILTER_VALIDATE_EMAIL)) {
        print_r($registro);
    } else {
        echo "Email inválido: " . $registro['email'] . "\n";
    }
}

fclose($arquivo);
?>
```

---

## ✅ **Dicas Importantes**

- Sempre use **fopen()** e **fclose()** corretamente.
    
- Defina o **delimitador** correto (`,` ou `;`).
    
- Valide os dados lidos com **filtros**.
    
- Cuidado com **caracteres especiais** e **codificações**.
    
- Para **arquivos muito grandes**, prefira `fgetcsv()` linha por linha, ao invés de `file()`.
    

---

## 🚫 **Erros Comuns ao Trabalhar com CSV**

|Erro|Como Evitar|
|---|---|
|Ler o arquivo inteiro na memória com `file()` em arquivos grandes|Use `fgetcsv()` linha por linha|
|Não validar o delimitador correto|Verifique se é vírgula ou ponto e vírgula|
|Gerar CSV sem cabeçalho|Sempre defina cabeçalhos claros|
|Deixar o arquivo aberto|Sempre feche com `fclose()`|
|Quebra de caracteres especiais|Certifique-se da codificação correta (UTF-8)|

---

## ✅ **Resumo das Funções para Manipulação de CSV**

|Função|O que faz|
|---|---|
|`fgetcsv()`|Lê uma linha CSV como array|
|`fputcsv()`|Escreve um array como linha CSV|
|`fopen()` / `fclose()`|Abre/Fecha arquivos|
|`file()`|Lê todas as linhas como array|
|`file_get_contents()`|Lê tudo como string|
|`utf8_encode()`|Ajusta caracteres especiais UTF-8|
|`filter_var()`|Validação de dados (emails, números, etc.)|
