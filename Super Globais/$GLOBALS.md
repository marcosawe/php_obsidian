# 🌍 **$GLOBALS em [[PHP]] - Guia Completo**

## ✅ **O que é $GLOBALS?**

- `$GLOBALS` é uma **superglobal associativa** que contém **todas as variáveis declaradas no escopo global do script**.
    
- Permite **acessar e modificar variáveis globais dentro de funções, métodos ou escopos restritos**, mesmo sem a palavra-chave `global`.
    
- Sempre **disponível em qualquer lugar do script**.
    

---

## 🧠 **Como Funciona?**

Imagine `$GLOBALS` como um **grande array associativo** em que:

- As **chaves** são os **nomes das variáveis globais**.
    
- Os **valores** são os **valores dessas variáveis**.
    

---

## 📝 **Sintaxe**

```php
$GLOBALS['nome_da_variavel']
```

---

## 💻 **Exemplo Básico**

```php
<?php
$mensagem = "Olá Mundo";

function exibirMensagem() {
    echo $GLOBALS['mensagem'];
}

exibirMensagem(); // Saída: Olá Mundo
?>
```

---

## ⚙️ **Manipulando Variáveis Globais**

```php
<?php
$a = 10;
$b = 20;

function soma() {
    $GLOBALS['resultado'] = $GLOBALS['a'] + $GLOBALS['b'];
}

soma();
echo $resultado; // Saída: 30
?>
```

---

## 🗂️ **Vantagem**

- Permite acessar **qualquer variável global** dentro de qualquer **escopo fechado** como funções e métodos **sem declarar globalmente**.
    

---

## ⚠️ **O Que NÃO Fazer com $GLOBALS**

- ❌ **Evitar uso excessivo**: Dificulta a **manutenção** do código.
    
- ❌ **Evitar alterar variáveis sem controle**: Pode gerar **conflitos de nomes**.
    
- ❌ **Evitar depender de variáveis globais**: Quebram a lógica de encapsulamento.
    

---

## ✅ **Melhor Forma de Usar $GLOBALS**

- Usar apenas para **variáveis realmente globais e compartilhadas**.
    
- Preferir **injeção de dependência** em projetos maiores.
    
- Evitar em **orientação a objetos** (use atributos e métodos).
    

---

## 🛠️ **Exemplo Correto e Controlado**

```php
<?php
$config = [
    'site' => 'MeuSite.com',
    'versao' => '1.0'
];

function exibirConfig() {
    if (isset($GLOBALS['config'])) {
        echo "Site: " . $GLOBALS['config']['site'];
        echo " - Versão: " . $GLOBALS['config']['versao'];
    }
}

exibirConfig(); // Site: MeuSite.com - Versão: 1.0
?>
```

---

## 🧑‍💻 **Exemplo Inseguro (Evitar)**

```php
<?php
$username = "admin";

function alterarUsuario() {
    $GLOBALS['username'] = "hacker"; // Pode causar falhas de segurança
}

alterarUsuario();
echo $username; // hacker (não desejado)
?>
```

---

## ✅ **Resumo Rápido**

|Vantagens|Desvantagens|
|---|---|
|Acesso global fácil a variáveis|Risco de sobrescrita de variáveis|
|Útil para variáveis compartilhadas|Dificulta a manutenção em projetos grandes|
|Funciona em qualquer escopo|Quebra o encapsulamento de boas práticas|

---

## ✅ **Alternativas Mais Seguras**

- Usar `global $var` **com moderação**.
    
- Passar valores como **parâmetros de funções**.
    
- Usar **propriedades de classes** em **programação orientada a objetos**.
    

---

## 🏆 **Conclusão**

- `$GLOBALS` é **poderoso** mas **perigoso se mal utilizado**.
    
- Use com **cuidado e controle**.
    
- Em **sistemas modernos**, prefira **injeção de dependência** e **POO**.
    

---
