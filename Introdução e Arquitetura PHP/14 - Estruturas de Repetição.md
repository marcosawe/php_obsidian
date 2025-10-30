# 🔁 Estruturas de Repetição em [[PHP]] – Guia Completo

As estruturas de repetição servem para **executar um bloco de código múltiplas vezes**, geralmente até que uma condição seja satisfeita.

---

## 🧱 **1. while**

Executa o bloco **enquanto** a condição for verdadeira.

### 🧠 Sintaxe:

```php
while (condição) {
    // código
}
```

### 💡 Exemplo:

```php
$i = 1;
while ($i <= 5) {
    echo "Valor: $i<br>";
    $i++;
}
```

---

## 🔁 **2. do...while**

Semelhante ao `while`, **mas executa pelo menos uma vez**, mesmo que a condição seja falsa.

### 🧠 Sintaxe:

```php
do {
    // código
} while (condição);
```

### 💡 Exemplo:

```php
$i = 1;
do {
    echo "Valor: $i<br>";
    $i++;
} while ($i <= 5);
```

---

## 🔢 **3. for**

Ideal quando você sabe **quantas vezes o laço deve rodar**.

### 🧠 Sintaxe:

```php
for (inicialização; condição; incremento) {
    // código
}
```

### 💡 Exemplo:

```php
for ($i = 0; $i < 5; $i++) {
    echo "Loop: $i<br>";
}
```

---

## 🗂️ **4. foreach**

Usado para percorrer **arrays e objetos**.

### 🧠 Sintaxe:

```php
foreach ($array as $valor) {
    // código
}

foreach ($array as $chave => $valor) {
    // código
}
```

### 💡 Exemplo:

```php
$nomes = ["João", "Maria", "Pedro"];

foreach ($nomes as $nome) {
    echo "Nome: $nome<br>";
}

$idades = ["João" => 30, "Maria" => 25];
foreach ($idades as $nome => $idade) {
    echo "$nome tem $idade anos<br>";
}
```

---

## 🛑 **5. break e continue**

### 🔹 `break`: Interrompe totalmente o loop atual.

```php
for ($i = 1; $i <= 10; $i++) {
    if ($i === 5) break;
    echo "$i ";
}
// Saída: 1 2 3 4
```

### 🔹 `continue`: Pula a iteração atual e segue para a próxima.

```php
for ($i = 1; $i <= 5; $i++) {
    if ($i === 3) continue;
    echo "$i ";
}
// Saída: 1 2 4 5
```

---

## 🧭 **6. Laços Aninhados (Nested Loops)**

Você pode colocar um loop dentro de outro:

```php
for ($i = 1; $i <= 3; $i++) {
    for ($j = 1; $j <= 2; $j++) {
        echo "[$i, $j] ";
    }
}
// Saída: [1, 1] [1, 2] [2, 1] ...
```

---

## 🎯 **7. Laços com `match`, `switch`, e arrays**

### Usando `foreach` com `match` (PHP 8+):

```php
$itens = ['maçã', 'banana', 'morango'];

foreach ($itens as $fruta) {
    echo match ($fruta) {
        'maçã' => "É uma maçã<br>",
        'banana' => "É uma banana<br>",
        default => "Outra fruta<br>"
    };
}
```

---

## 🧼 **8. Boas Práticas**

- Sempre **inicialize variáveis** fora do loop.
    
- Evite loops infinitos, a menos que você controle com `break`.
    
- Prefira `foreach` para arrays.
    
- Use `continue` com moderação para não deixar o loop confuso.
    
- Evite usar `for` em arrays (menos legível que `foreach`).
    
- Evite `while(true)` sem `break`, a menos que seja realmente necessário.
    

---

## 🧪 **9. Curiosidade: Loop Infinito controlado**

```php
while (true) {
    // lógica de saída
    if ($algumaCondicao) break;
}
```

---

## ✅ Resumão dos Loops

|Estrutura|Quando usar|
|---|---|
|`while`|Quando não se sabe quantas vezes vai repetir|
|`do...while`|Quando precisa executar pelo menos uma vez|
|`for`|Quando sabe quantas vezes o loop rodará|
|`foreach`|Para percorrer arrays ou objetos|

---

Se quiser, posso complementar com:

- 📝 Exercícios práticos
    
- 🧩 Desafios com loops aninhados
    
- 📄 PDF de referência
    
- 🧠 Simulações passo a passo com variáveis
	

## *Iteradores ⏳*

[[Iteradores]]
