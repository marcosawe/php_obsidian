# 🔄 **Iteradores em PHP – Guia Completo**

---

## 📌 O que é um Iterador?

Um **iterador** é um objeto que pode ser percorrido com um `foreach`. PHP usa iteradores para permitir que você percorra coleções de forma controlada e personalizável.

Em vez de usar apenas arrays, você pode criar **objetos personalizados** que também funcionam com `foreach`, `while`, etc.

---

## 🧰 **Interface Iterator**

A interface básica para criar um iterador é:

```php
interface Iterator {
    public function current();      // Retorna o valor atual
    public function key();          // Retorna a chave atual
    public function next();         // Move para o próximo item
    public function rewind();       // Volta ao primeiro item
    public function valid();        // Verifica se a posição atual é válida
}
```

---

## 🧪 Exemplo prático de um iterador personalizado:

```php
class MeuIterador implements Iterator {
    private $dados = [];
    private $pos = 0;

    public function __construct($dados) {
        $this->dados = $dados;
    }

    public function current() {
        return $this->dados[$this->pos];
    }

    public function key() {
        return $this->pos;
    }

    public function next() {
        ++$this->pos;
    }

    public function rewind() {
        $this->pos = 0;
    }

    public function valid() {
        return isset($this->dados[$this->pos]);
    }
}

// Exemplo de uso
$lista = new MeuIterador(["PHP", "JavaScript", "Python"]);
foreach ($lista as $item) {
    echo "$item<br>";
}
```

---

## 🔁 Interfaces Relacionadas

### 🔸 `IteratorAggregate`

Mais simples de implementar do que `Iterator`. Só precisa retornar outro iterador (como um array ou objeto que implemente `Iterator`):

```php
class ListaDeFrutas implements IteratorAggregate {
    private $frutas = ["Maçã", "Banana", "Uva"];

    public function getIterator(): Traversable {
        return new ArrayIterator($this->frutas);
    }
}

$frutas = new ListaDeFrutas();
foreach ($frutas as $fruta) {
    echo "$fruta<br>";
}
```

---

## 🧱 Classes internas que implementam iteradores

PHP já fornece diversas classes que implementam essas interfaces:

|Classe|Descrição|
|---|---|
|`ArrayIterator`|Permite iterar arrays com objeto|
|`DirectoryIterator`|Itera diretórios e arquivos|
|`RecursiveIteratorIterator`|Para estruturas recursivas|
|`FilterIterator`|Permite filtrar os elementos durante iteração|
|`RegexIterator`|Itera usando expressões regulares|
|`LimitIterator`|Itera parte de uma coleção (ex: da posição X até Y)|
|`CachingIterator`|Permite caching do resultado da iteração|

---

## 🔎 Exemplo com `ArrayIterator`

```php
$dados = new ArrayIterator(["PHP", "JS", "Go"]);

foreach ($dados as $linguagem) {
    echo $linguagem . "<br>";
}
```

---

## 🧹 Exemplo com `FilterIterator`

Filtrando apenas os números pares:

```php
class ParesIterator extends FilterIterator {
    public function accept() {
        return $this->current() % 2 === 0;
    }
}

$numeros = new ArrayIterator(range(1, 10));
$pares = new ParesIterator($numeros);

foreach ($pares as $num) {
    echo "$num ";
}
// Saída: 2 4 6 8 10
```

---

## 🧬 Iteradores Recursivos

Para lidar com estruturas **aninhadas**, como diretórios ou árvores:

```php
$iterator = new RecursiveIteratorIterator(
    new RecursiveDirectoryIterator(".")
);

foreach ($iterator as $file) {
    echo $file . "<br>";
}
```

---

## 🧠 Vantagens dos Iteradores

- 🔁 Funcionalidade do `foreach` com objetos
    
- ♻️ Lazy loading: consome memória somente conforme avança
    
- 🔧 Flexibilidade para criar comportamentos personalizados
    
- 🔍 Pode ser combinado com filtros, buscas e transformações
    

---

## ✅ Boas Práticas

- Prefira `IteratorAggregate` se só vai retornar uma coleção
    
- Use `FilterIterator` ou `RegexIterator` para lógica de filtragem elegante
    
- Iteradores são perfeitos para **ler grandes arquivos**, **API paginadas**, ou **grandes diretórios**
    
- Sempre implemente `rewind()`, mesmo que não vá usar com `while`
    

---

## 📚 Conclusão

PHP vai além dos arrays simples com seus **iteradores poderosos e extensíveis**. Usar iteradores permite criar código mais limpo, reutilizável e eficiente para trabalhar com dados complexos, grandes ou dinâmicos.

---

- Exemplos mais avançados (como iteradores com banco de dados)
    [[Exemplos de Iteradores]]
- Exercícios
	[[Exercícios de Iteradores]]
- Comparativo entre `foreach`, `Iterator` e `Generator`
    [[Comparativos entre Iteradores]]
- Exportar isso em PDF ou cheatsheet visual
    [[Cheatsheet Visual Iteradores]]