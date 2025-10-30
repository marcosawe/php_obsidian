# 🧩 **Guia Completo e Detalhado sobre Funções em [[PHP]]**

## 🔍 **Introdução às Funções em PHP**

Funções representam um dos conceitos mais fundamentais na programação PHP, servindo como blocos de construção essenciais para criar código organizado, reutilizável e eficiente. Vamos explorar minuciosamente todos os aspectos das funções em PHP.

### **Definição e Propósito**

Uma função é um conjunto de instruções que:
1. Executa uma tarefa específica
2. Pode receber dados de entrada (parâmetros)
3. Pode retornar um resultado
4. Pode ser invocada múltiplas vezes

### **Vantagens Principais**
- **Reutilização de código**: Escreva uma vez, use muitas vezes
- **Modularização**: Divide problemas complexos em partes menores
- **Manutenibilidade**: Facilita atualizações e correções
- **Legibilidade**: Código mais organizado e compreensível
- **Escopo isolado**: Variáveis dentro da função não afetam o escopo global

## 🏗 **Anatomia de uma Função PHP**

### **Estrutura Básica Completa**

```php
function nomeDaFunção(tipo $parametro1 = padrão, tipo $parametro2 = padrão): tipoRetorno {
    // Corpo da função
    // Pode conter qualquer código PHP válido
    // Pode ter zero ou mais declarações return
    
    return $valor; // Opcional
}
```

### **Componentes Detalhados**

1. **Palavra-chave `function`**
   - Indica o início da declaração de uma função
   - Deve ser escrita em minúsculas

2. **Nome da função**
   - Regras de nomenclatura:
     - Deve começar com letra ou sublinhado
     - Pode conter letras, números e sublinhados
     - Case-insensitive (mas recomenda-se consistência)
   - Boas práticas:
     - Use verbos para ações (ex: `calcularTotal()`)
     - Use substantivos para funções que retornam valores (ex: `getUsuario()`)
     - Siga um padrão de nomenclatura consistente

3. **Parênteses `()`**
   - Contêm a lista de parâmetros
   - Podem estar vazios se não houver parâmetros
   - Cada parâmetro segue o formato: `tipo $nome = valorPadrão`

4. **Chaves `{}`**
   - Delimitam o corpo da função
   - Contêm todas as instruções executáveis
   - Criam um escopo local para variáveis

5. **Declaração `return`**
   - Encerra a execução da função
   - Pode retornar qualquer tipo de dado ou nenhum (`void`)
   - Uma função pode ter múltiplos pontos de retorno

## 📝 **Declaração e Chamada de Funções**

### **Declaração (Definição)**
Ocorre quando você cria a função. A função não é executada neste momento, apenas definida para uso posterior.

### **Chamada (Invocação)**
Ocorre quando você executa a função usando seu nome seguido de parênteses.

```php
// Declaração
function mostrarMensagem() {
    echo "Esta é uma mensagem importante!";
}

// Chamada
mostrarMensagem(); // Executa o código dentro da função
```

### **Ordem de Declaração**
Em PHP, funções podem ser chamadas antes de serem declaradas no código, graças ao hoisting.

```php
chamarFunção(); // Funciona mesmo antes da declaração

function chamarFunção() {
    echo "Função chamada com sucesso!";
}
```

## 🧮 **Parâmetros e Argumentos**

### **Diferença Fundamental**
- **Parâmetro**: Variável listada na declaração da função
- **Argumento**: Valor concreto passado durante a chamada

### **Passagem de Parâmetros**
PHP suporta vários tipos de passagem de parâmetros:

1. **Por valor (padrão)**
   - A função recebe uma cópia do valor
   - Alterações não afetam a variável original

```php
function incrementar($numero) {
    $numero++;
    echo $numero; // 6
}

$valor = 5;
incrementar($valor);
echo $valor; // 5 (não alterado)
```

2. **Por referência**
   - A função recebe acesso à variável original
   - Alterações afetam a variável externa
   - Usa o operador `&`

```php
function incrementarReferencia(&$numero) {
    $numero++;
}

$valor = 5;
incrementarReferencia($valor);
echo $valor; // 6 (valor alterado)
```

### **Parâmetros Opcionais**
Parâmetros podem ter valores padrão, tornando-os opcionais:

```php
function criarConexao($host = 'localhost', $usuario = 'root', $senha = '', $banco = 'teste') {
    // Lógica de conexão
}

criarConexao(); // Usa todos os padrões
criarConexao('meuservidor.com'); // Só altera o host
```

### **Type Hinting (Dica de Tipo)**
PHP permite especificar os tipos esperados para parâmetros:

```php
function calcularMedia(float $nota1, float $nota2, float $nota3): float {
    return ($nota1 + $nota2 + $nota3) / 3;
}
```

Tipos suportados:
- `int`, `float`, `string`, `bool`, `array`
- `object` (qualquer objeto)
- Nomes de classe/interfaces (ex: `PDO`, `DateTime`)
- `iterable` (array ou objeto Traversable)
- `?tipo` (nullable - PHP 7.1+)
- `mixed` (qualquer tipo - PHP 8.0+)
- `callable` (funções/métodos chamáveis)

## 🔙 **Valores de Retorno**

### **Características**
- Funções podem retornar qualquer tipo de dado
- `return` encerra imediatamente a execução da função
- Pode haver múltiplos pontos de retorno
- Se omitido, retorna `null`

### **Type Declaration (Declaração de Tipo de Retorno)**
PHP 7+ permite especificar o tipo de retorno:

```php
function dividir(int $a, int $b): float {
    return $a / $b;
}
```

### **Retorno Múltiplo**
Embora uma função só possa retornar um valor, você pode:
1. Retornar um array
2. Retornar um objeto
3. Usar listas de desestruturação (PHP 7.1+)

```php
function estatisticas(array $valores): array {
    return [
        'media' => array_sum($valores) / count($valores),
        'max' => max($valores),
        'min' => min($valores)
    ];
}

['media' => $media, 'max' => $max] = estatisticas([1, 2, 3]);
```

## 🏗 **Funções Avançadas**

### **1. Funções Anônimas (Closures)**
Funções sem nome, atribuíveis a variáveis ou passadas como argumentos.

```php
$quadrado = function($n) {
    return $n * $n;
};

echo $quadrado(4); // 16
```

**Características:**
- Podem ser armazenadas em variáveis
- Podem ser passadas como argumentos
- Podem ser retornadas por outras funções
- Podem herdar variáveis do escopo pai com `use`

```php
$multiplicador = 3;

$funcao = function($n) use ($multiplicador) {
    return $n * $multiplicador;
};
```

### **2. Funções Recursivas**
Funções que chamam a si mesmas, úteis para problemas com estrutura recursiva.

```php
function fatorial(int $n): int {
    if ($n <= 1) return 1;
    return $n * fatorial($n - 1);
}
```

**Considerações:**
- Devem ter uma condição de parada
- Consomem mais memória (pilha de chamadas)
- Podem ser convertidas para versões iterativas

### **3. Funções Variádicas**
Aceitam número variável de argumentos usando `...` (operador splat).

```php
function soma(...$numeros) {
    return array_sum($numeros);
}

echo soma(1, 2, 3, 4); // 10
```

**Funcionamento:**
- Coleta todos os argumentos em um array
- Pode ser combinado com parâmetros normais
- Útil para funções de wrapper ou decoradores

### **4. Generators (Geradores)**
Funções que produzem uma sequência de valores usando `yield`.

```php
function intervalo($inicio, $fim, $passo = 1) {
    for ($i = $inicio; $i <= $fim; $i += $passo) {
        yield $i;
    }
}

foreach (intervalo(1, 10) as $numero) {
    echo $numero . ' ';
}
```

**Vantagens:**
- Economia de memória (gera valores sob demanda)
- Mantêm estado entre chamadas
- Útil para processamento de grandes datasets

## 🛠 **Práticas Recomendadas**

### **1. Design de Funções**
- **Princípio da responsabilidade única**: Cada função deve fazer uma coisa bem
- **Nomes descritivos**: O nome deve indicar claramente a função
- **Limite de parâmetros**: Idealmente 3-4 no máximo
- **Coesão alta**: Todos os comandos devem estar relacionados ao propósito

### **2. Tratamento de Erros**
- Valide parâmetros no início da função
- Use exceções para erros recuperáveis
- Documente pré-condições e pós-condições

```php
function dividir($a, $b) {
    if (!is_numeric($a) || !is_numeric($b)) {
        throw new InvalidArgumentException("Ambos argumentos devem ser numéricos");
    }
    if ($b == 0) {
        throw new DivisionByZeroError("Divisão por zero não permitida");
    }
    return $a / $b;
}
```

### **3. Documentação**
Use padrão PHPDoc para documentação:

```php
/**
 * Calcula o IMC (Índice de Massa Corporal)
 * 
 * @param float $peso Peso em quilogramas
 * @param float $altura Altura em metros
 * @return float Valor do IMC calculado
 * @throws InvalidArgumentException Se peso ou altura forem inválidos
 */
function calcularIMC($peso, $altura): float {
    if ($peso <= 0 || $altura <= 0) {
        throw new InvalidArgumentException("Peso e altura devem ser positivos");
    }
    return $peso / ($altura * $altura);
}
```

### **4. Performance**
- Evite funções muito grandes (mais difíceis de otimizar)
- Considere declarações de tipo para melhor performance
- Funções estáticas são ligeiramente mais rápidas

## 🔧 **Funções Nativas Úteis**

### **Manipulação de Strings**
- `strlen()`: Comprimento da string
- `substr()`: Extrai parte da string
- `strpos()`: Encontra posição de substring
- `str_replace()`: Substitui ocorrências
- `trim()`: Remove espaços em branco
- `explode()`/`implode()`: Converte entre string e array

### **Trabalhando com Arrays**
- `array_map()`: Aplica função a todos elementos
- `array_filter()`: Filtra elementos
- `array_reduce()`: Reduz array a um valor
- `array_merge()`: Combina arrays
- `array_keys()`/`array_values()`: Obtém chaves ou valores

### **Funções Matemáticas**
- `abs()`: Valor absoluto
- `round()`: Arredondamento
- `ceil()`/`floor()`: Arredonda para cima/baixo
- `min()`/`max()`: Menor/maior valor
- `rand()`/`mt_rand()`: Números aleatórios

### **Funções de Data/Hora**
- `date()`: Formata data/hora
- `time()`: Timestamp atual
- `strtotime()`: Converte string para timestamp
- `DateTime`: Classe OO para manipulação de datas

## 🏁 **Conclusão**

Funções em PHP são ferramentas poderosas que, quando usadas corretamente, podem:
- Melhorar significativamente a organização do código
- Aumentar a reutilização e reduzir duplicação
- Facilitar a manutenção e colaboração
- Tornar o código mais testável e confiável

Dominar todos os aspectos das funções é essencial para se tornar um desenvolvedor PHP proficiente. Este guia abrangente cobre desde os conceitos mais básicos até técnicas avançadas, fornecendo uma base sólida para o desenvolvimento eficiente em PHP.