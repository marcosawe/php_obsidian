# 📝 **Escrita em Arquivos no [[PHP]] - Guia Completo**

Escrever em arquivos no PHP é um recurso extremamente útil para gerar logs, relatórios, backups, armazenar dados temporários, ou mesmo criar arquivos de configuração dinâmica.

---

## 📚 **Funções Essenciais para Escrita**

|Função|Descrição|
|---|---|
|`fopen()`|Abre ou cria um arquivo|
|`fwrite()` / `fputs()`|Escreve conteúdo no arquivo|
|`file_put_contents()`|Escreve conteúdo diretamente, de forma simplificada|
|`fclose()`|Fecha o arquivo após o uso|
|`fflush()`|Garante que o conteúdo seja escrito imediatamente|

---

## ✅ **Modos de Abertura com `fopen()`**

|Modo|Descrição|
|---|---|
|`'w'`|Escrita. Apaga o conteúdo se o arquivo já existir.|
|`'w+'`|Leitura e escrita. Apaga o conteúdo se já existir.|
|`'a'`|Adiciona no final do arquivo, sem apagar o conteúdo existente.|
|`'a+'`|Leitura e escrita, adiciona no final.|
|`'x'`|Criação exclusiva. Falha se o arquivo existir.|
|`'x+'`|Leitura e escrita, criação exclusiva.|

---

## 🧑‍💻 **Exemplo 1: Criando e Escrevendo com `fopen()` + `fwrite()`**

```php
<?php
$arquivo = fopen('registro.txt', 'w'); // 'w' cria ou sobrescreve

if ($arquivo) {
    fwrite($arquivo, "Primeira linha de conteúdo.\n");
    fwrite($arquivo, "Segunda linha.\n");
    fclose($arquivo);
    echo "Arquivo criado e escrito com sucesso.";
} else {
    echo "Erro ao abrir o arquivo.";
}
?>
```

---

## 🧑‍💻 **Exemplo 2: Adicionando Conteúdo sem Apagar (`a` Modo)**

```php
<?php
$arquivo = fopen('registro.txt', 'a'); // 'a' adiciona ao final

if ($arquivo) {
    fwrite($arquivo, "Nova linha adicionada.\n");
    fclose($arquivo);
    echo "Conteúdo adicionado com sucesso.";
}
?>
```

---

## 🧑‍💻 **Exemplo 3: Escrita Simplificada com `file_put_contents()`**

```php
<?php
file_put_contents('relatorio.txt', "Relatório gerado em ".date('Y-m-d H:i:s')."\n");

// Adicionando sem sobrescrever (FILE_APPEND)
file_put_contents('relatorio.txt', "Nova entrada de log.\n", FILE_APPEND);
?>
```

---

## 🧠 **Comparação entre fwrite() e file_put_contents()**

|Critério|`fwrite()` + `fopen()`|`file_put_contents()`|
|---|---|---|
|Controle de abertura|Maior controle (modo, ponteiro)|Simples (menos controle)|
|Várias escritas|Mais eficiente em múltiplas linhas|Reabre o arquivo a cada chamada|
|Append (adicionar conteúdo)|Usa modo `'a'`|Usa flag `FILE_APPEND`|
|Simplicidade|Mais verboso|Mais direto e fácil|

---

## 🛠️ **Boas Práticas para Escrita em Arquivos**

1. ✅ **Verificar se o arquivo foi aberto com sucesso:**
    
    ```php
    if ($arquivo) { ... }
    ```
    
2. ✅ **Fechar o arquivo após o uso:**
    
    ```php
    fclose($arquivo);
    ```
    
3. ✅ **Evitar sobrescrever arquivos importantes sem confirmação.**
    
4. ✅ **Usar `FILE_APPEND` para preservar conteúdo existente.**
    
5. ✅ **Garantir permissões de escrita no diretório do servidor.**
    
6. ✅ **Sanitizar o conteúdo se ele vier de usuários.**
    
7. ✅ **Considerar o uso de `fflush()` em sistemas de log crítico.**
    

---

## ⚠️ **O Que NÃO Fazer**

- ❌ **Escrever arquivos em diretórios públicos da web** sem necessidade.
    
- ❌ **Permitir que usuários definam o nome do arquivo diretamente (Risco de path traversal).**
    
- ❌ **Gravar informações sensíveis em arquivos desprotegidos.**
    
- ❌ **Esquecer de fechar o arquivo, o que pode causar vazamentos de recursos.**
    
- ❌ **Sobrescrever arquivos sem validar.**
    

---

## 🛡️ **Exemplo Seguro com Validação de Entrada**

```php
<?php
$mensagem = filter_input(INPUT_POST, 'mensagem', FILTER_SANITIZE_STRING);

if ($mensagem) {
    file_put_contents('log.txt', htmlspecialchars($mensagem)."\n", FILE_APPEND);
    echo "Mensagem registrada com segurança.";
} else {
    echo "Nenhuma mensagem recebida.";
}
?>
```

---

# ✅ **Conclusão**

PHP oferece:

- **Total controle com `fopen()` e `fwrite()`**.
    
- **Facilidade com `file_put_contents()`**.
    
- **Modos específicos para sobrescrever ou adicionar conteúdo**.
    
- **Boas práticas para manter seus arquivos organizados e seguros**.
    

---

Se você quiser, posso criar:

- 📝 Um **exercício prático** simulando um **gerador de relatórios**.
    
- 🗃️ Um **mini sistema de registros** com **formulário web**.
    

Me diga qual você prefere! 🚀📂