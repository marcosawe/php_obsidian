# 📥 Entrada, Manipulação e Saída de Dados no [[PHP]] (Modo Terminal / CLI)

---

## 📌 [[Entrada de Dados]]

Em PHP, para capturar dados via terminal (modo **CLI**), utilizamos a função `readline()`, que pausa a execução e aguarda a entrada do usuário.

### 📄 Exemplo: Lendo uma string

```php
<?php

$nome = readline("Digite seu nome: ");
echo "Bem-vindo, {$nome}!" . PHP_EOL;

```

> PHP_EOL é usado para garantir quebra de linha adequada no terminal, independente do sistema operacional.

---

### 🔁 Convertendo entrada para tipos numéricos

Como `readline()` retorna **sempre uma string**, é necessário converter para o tipo desejado:

```php
<?php

$entrada = readline("Digite um número: ");
$numero = (int) $entrada; // Conversão para inteiro

echo "O dobro do número digitado é " . ($numero * 2) . PHP_EOL;

```

### Outras conversões comuns:

|Conversão|Exemplo|
|---|---|
|Inteiro|`(int) $entrada`|
|Float|`(float) $entrada` ou `floatval($entrada)`|
|Booleano|`(bool) $entrada`|
|String|`(string) $entrada` (geralmente desnecessário)|

> 🔒 Validação: Em aplicações reais, sempre valide a entrada com is_numeric(), ctype_digit(), filter_var(), etc.

---

## 🧵 [[Formatação de Strings]]

PHP oferece várias formas de manipular e formatar strings.

### ✅ Interpolação de Variáveis

```php
$nome = "Maria";
$idade = 25;

echo "Meu nome é {$nome} e tenho {$idade} anos." . PHP_EOL;

```

> As chaves {} ajudam a delimitar variáveis dentro de strings complexas.

---

### 📐 Formatando Números com `number_format()`

```php
$numero = 123.456789;

echo number_format($numero, 2); // Saída: 123.46
echo PHP_EOL;
echo number_format($numero, 4); // Saída: 123.4568

```

### Sintaxe:

```php
number_format(float $numero, int $casas, string $sep_decimal, string $sep_milhar)

```

```php
echo number_format(12345.678, 2, ',', '.'); // Saída: 12.345,68

```

---

### 📦 Usando `sprintf()` (formatação precisa)

```php
$valor = 987.6543;

echo sprintf("O valor formatado é: %.3f", $valor); // Saída: O valor formatado é: 987.654

```

> Ideal para criar strings com valores formatados sem imprimir diretamente na tela.

---

## 📤 [[Saída de Dados]]

Em PHP, a saída no terminal (CLI) é feita com `echo`, `print` ou `fwrite(STDOUT, ...)`.

### 🧾 Exemplos de saída

```php
echo "Olá, Mundo!" . PHP_EOL;

echo "Sem quebra de linha.";
echo " Continua na mesma linha." . PHP_EOL;

```

### Alternativas:

```php
print("Texto com print." . PHP_EOL);

fwrite(STDOUT, "Saída usando fwrite.\\n");

```

---

## 🛠️ Extras úteis para CLI

### ⌨️ Lendo números com validação simples

```php
do {
    $entrada = readline("Digite um número inteiro: ");
} while (!ctype_digit($entrada));

$numero = (int) $entrada;
echo "Número digitado: {$numero}" . PHP_EOL;

```

### 🎯 Detectando ambiente CLI

```php
if (php_sapi_name() === 'cli') {
    echo "Rodando via terminal." . PHP_EOL;
}

```

---

## ✅ Conclusão

Com os recursos nativos de entrada (`readline()`), saída (`echo`, `print`, `fwrite`), e formatação (`number_format()`, `sprintf()`), o PHP permite criar **ferramentas robustas em terminal**, tais como:

- Scripts de manutenção
- Ferramentas administrativas
- CLI tools com `Symfony Console` ou `Laravel Artisan`
- Testes automatizados
- Workers e filas com supervisores

Se quiser, posso expandir com:

- Criação de **CLI interativo com menu**
- Uso da biblioteca **Symfony Console**
- Scripts que leem e escrevem arquivos
- Geração de relatórios de terminal

Me avisa se quer seguir por esse caminho!