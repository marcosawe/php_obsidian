# 🗒️ Comentários em [[PHP]]

Os **comentários** são essenciais para documentar, explicar trechos de código e melhorar a legibilidade da aplicação. Em projetos reais, eles ajudam não só você, mas qualquer desenvolvedor que trabalhe no código posteriormente — principalmente em times e projetos de médio ou grande porte.

---

## 🧩 Tipos de Comentário em PHP

PHP suporta **três formas principais** de comentário:

---

### 🔹 Comentário de uma linha

Existem **duas sintaxes** aceitas para comentários de uma única linha:

```php
<?php

// Este é um comentário com duas barras
# Este é um comentário com cerquilha

echo "Hello, World!"; // Comentário ao lado do código
```

- `//`: mais utilizado e considerado padrão
- `#`: menos comum, mas suportado (herança da sintaxe do shell)

> Use comentários de uma linha para **explicações rápidas e diretas** sobre uma variável, lógica, ou condição específica.

---

### 🔸 Comentário de múltiplas linhas

Para comentários mais longos ou que envolvem **documentação de blocos de código**, utilize:

```php
<?php

/*
Este é um comentário de múltiplas linhas.
Ideal para documentar blocos inteiros, explicar funções
ou descrever comportamentos complexos.
*/

echo "Código funcional após comentário.";
```

---

## ✅ Boas Práticas com Comentários

### 📌 Quando comentar?

|Situação|Justificativa|
|---|---|
|Explicação de regras de negócio|Ex: "Se o usuário estiver inativo há 30 dias, suspender"|
|Justificar exceções ou workarounds|"Correção temporária devido a limitação da API externa"|
|Documentar funções, classes ou métodos|Usar `PHPDoc` padrão|
|Divisão lógica de grandes blocos|Facilita leitura e manutenção|

---

## 🧾 Exemplo com uso real e contextualizado

```php
<?php

// Verifica se o usuário está logado
if (!$usuarioAutenticado) {
    // Redireciona para login se não estiver autenticado
    header('Location: /login.php');
    exit;
}

/*
Calcula o total do pedido com desconto aplicado
Regra: se cliente for VIP, aplica 10% de desconto
*/
$total = calcularTotalPedido($itens, $clienteVIP);

// Exibe o valor final formatado
echo "Total a pagar: R$ " . number_format($total, 2, ',', '.');
```

---

## 🧪 Comentários em Documentação ([[PHPDoc]])

Usando **PHPDoc**, você pode gerar documentação automática, integração com IDEs, e auxiliar ferramentas como PHPStan e Psalm.

```php
/**
 * Calcula o total de uma compra com desconto.
 *
 * @param array $itens Lista de itens no carrinho
 * @param bool $vip Se o cliente é VIP
 * @return float Valor total com desconto aplicado
 */
function calcularTotalPedido(array $itens, bool $vip): float {
    $total = array_sum(array_column($itens, 'preco'));

    if ($vip) {
        $total *= 0.90; // Aplica 10% de desconto
    }

    return $total;
}
```

---

## 🚫 O que evitar nos comentários

|Ruim|Melhor|
|---|---|
|Comentários óbvios ou redundantes|Deixe o código limpo e use nomes de variáveis claros|
|Código comentado em produção|Use versionamento (Git) e remova código morto|
|Comentários desatualizados|Atualize junto com a lógica que documenta|

**Exemplo ruim:**

```php
// Soma 2 + 2 e armazena em $x
$x = 2 + 2;
```

> Comentários **devem explicar o "porquê" e não o "como"** — o código já mostra o "como".

---

## ✅ Conclusão

- Use `//` para comentários diretos e rápidos
- Use `/* ... */` para trechos maiores ou explicações mais complexas
- Utilize `/** ... */` com anotações PHPDoc em funções, métodos e classes
- Comente com propósito: explique decisões, regras de negócio, exceções
- Evite comentários redundantes, confusos ou desatualizados

---

Se quiser, posso:

- Gerar templates PHPDoc personalizados para funções/classes
- Configurar ferramentas de análise estática como **PHPStan** para validar comentários
- Montar uma base de código documentada com padrões PSR

Quer que eu siga por algum desses caminhos?