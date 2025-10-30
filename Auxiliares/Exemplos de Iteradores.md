# 🚀 Exemplos Avançados com Iteradores em PHP

---

## 📁 **1. Iterando um diretório recursivamente**

Você pode usar `RecursiveDirectoryIterator` + `RecursiveIteratorIterator` para percorrer **todas as pastas e arquivos** de um diretório.

```php
$path = new RecursiveDirectoryIterator(__DIR__);
$files = new RecursiveIteratorIterator($path);

foreach ($files as $file) {
    if ($file->isFile()) {
        echo $file->getFilename() . "<br>";
    }
}
```

> 🔎 Útil para gerar listas de arquivos, backups, ou sistemas de busca.

---

## 🗃️ **2. Lendo arquivos grandes com SplFileObject (sem estourar a memória)**

```php
$file = new SplFileObject("grande.txt");

foreach ($file as $linha) {
    echo $linha . "<br>";
}
```

> 💡 Como `SplFileObject` é um iterador, ele **não carrega o arquivo inteiro** na memória. Ideal pra logs e CSVs gigantes.

---

## 🧪 **3. Iterador de filtro personalizado (números primos)**

```php
class PrimoIterator extends FilterIterator {
    public function accept() {
        $n = $this->current();
        if ($n < 2) return false;
        for ($i = 2; $i <= sqrt($n); $i++) {
            if ($n % $i === 0) return false;
        }
        return true;
    }
}

$numeros = new ArrayIterator(range(1, 100));
$primos = new PrimoIterator($numeros);

foreach ($primos as $p) {
    echo "$p ";
}
```

> 🔍 Mostra como criar **lógica de filtragem encapsulada** com elegância.

---

## 🧬 **4. Composição de iteradores (IteratorIterator)**

Você pode empacotar iteradores com lógica adicional:

```php
class MaiusculasIterator extends IteratorIterator {
    public function current() {
        return strtoupper(parent::current());
    }
}

$nomes = new ArrayIterator(["maria", "joão", "ana"]);
$maiusculos = new MaiusculasIterator($nomes);

foreach ($maiusculos as $nome) {
    echo "$nome<br>";
}
// Saída: MARIA, JOÃO, ANA
```

---

## 🗂️ **5. Iterador com Banco de Dados (PDO + Generator + IteratorAggregate)**

### Exemplo com `Generator` para iterar resultados do banco com eficiência:

```php
class UsuariosIterator implements IteratorAggregate {
    private PDO $pdo;

    public function __construct(PDO $pdo) {
        $this->pdo = $pdo;
    }

    public function getIterator(): Traversable {
        $stmt = $this->pdo->query("SELECT nome FROM usuarios");

        while ($row = $stmt->fetch(PDO::FETCH_ASSOC)) {
            yield $row['nome'];
        }
    }
}

$pdo = new PDO("mysql:host=localhost;dbname=teste", "root", "");
$usuarios = new UsuariosIterator($pdo);

foreach ($usuarios as $nome) {
    echo "$nome<br>";
}
```

> 🧠 Aqui usamos `yield` (gerador) para iterar resultados **sem carregar tudo de uma vez**.

---

## 📌 **Resumo: Por que usar iteradores avançados?**

| Caso de Uso                        | Solução com Iteradores            |
| ---------------------------------- | --------------------------------- |
| Ler diretórios recursivamente      | `RecursiveIteratorIterator`       |
| Processar arquivos grandes         | `SplFileObject`                   |
| Filtrar dados dinamicamente        | `FilterIterator`, `RegexIterator` |
| Encapsular lógica de transformação | `IteratorIterator`                |
| Integração com banco (eficiência)  | `Generator + IteratorAggregate`   |

---