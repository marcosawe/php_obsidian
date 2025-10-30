## 🏃 Como Executar Código [[PHP]] Localmente

### ✅ 1. Executando com o interpretador PHP nativo (modo CLI e servidor embutido)

A forma mais simples e leve de executar código PHP é instalando o próprio **[[interpretador PHP]]** na sua máquina.

### 🔧 Requisitos

- PHP instalado (versão 7.4 ou superior recomendada; ideal PHP 8.2+).
- Terminal (Bash, CMD, PowerShell, zsh, etc).

### 📥 Instalação

| Sistema         | Instalação                                                                                                                 |
| --------------- | -------------------------------------------------------------------------------------------------------------------------- |
| **[[Windows]]** | Instale via [](https://windows.php.net/)[https://windows.php.net](https://windows.php.net), ou use WSL (Linux no Windows). |
| **[[Linux]]**   | `sudo apt install php` (Debian/Ubuntu), ou `dnf install php` (Fedora).                                                     |
| **[[MacOS]]**   | `brew install php` com Homebrew.                                                                                           |

### ▶️ [[Executando scripts via CLI]]

```bash
php meu_script.php

```

### 🧪 Servidor embutido para testes HTTP

O PHP tem um **servidor embutido** ideal para desenvolvimento local:

```bash
php -S localhost:8000

```

> Esse comando serve arquivos PHP a partir do diretório atual. Ideal para testes rápidos.

---

### 🛠️ 2. Usando [[XAMPP]] ou [[WAMP]]

**XAMPP** (Windows/Linux/macOS) e **WAMP** (Windows) são pacotes completos que incluem:

- Apache (servidor HTTP)
- PHP
- MySQL/MariaDB
- phpMyAdmin

### 📥 Instalação

- Acesse [](https://www.apachefriends.org/)[https://www.apachefriends.org](https://www.apachefriends.org)
- Baixe o instalador para seu sistema operacional.
- Instale e execute o painel de controle (ex: `xampp-control.exe`).

### 📂 Estrutura

O diretório principal do projeto normalmente é:

```bash
C:\\xampp\\htdocs\\meu_projeto

```

### ▶️ Acessando pelo navegador

Com o Apache iniciado no painel XAMPP, acesse no browser:

```
<http://localhost/meu_projeto>

```

> Você precisa salvar seus arquivos .php dentro da pasta htdocs.

---

### 🐳 3. Executando PHP com Docker (opção profissional)

Usar **[[Docker]]** é a abordagem mais moderna e profissional, pois isola o ambiente e garante que a aplicação roda da mesma forma em qualquer máquina ou servidor.

### 🔧 Requisitos

- Docker instalado ([](https://www.docker.com/)[https://www.docker.com](https://www.docker.com))
- Editor de código (VS Code recomendado)
- Terminal

### 📁 Estrutura de projeto com `Dockerfile` básico

```bash
.
├── src/
│   └── index.php
├── Dockerfile
├── docker-compose.yml

```

### 🧱 `Dockerfile`

```
FROM php:8.3-cli

WORKDIR /var/www/html

COPY ./src /var/www/html

CMD ["php", "-S", "0.0.0.0:8000", "-t", "."]

```

### ⚙️ `docker-compose.yml`

```yaml
version: '3.8'

services:
  php:
    build: .
    ports:
      - "8000:8000"
    volumes:
      - ./src:/var/www/html

```

### ▶️ Comandos

```bash
# Build e sobe o container
docker-compose up --build

# Acesse em:
<http://localhost:8000>

```

> O código será automaticamente atualizado com volumes montados.

---

## 🧪 Ferramentas Complementares para Desenvolvimento

### 🔁 Hot reload com `docker + browser-sync`

Para projetos com HTML e PHP, é possível usar **BrowserSync** para recarregar automaticamente a página ao salvar o código.

### 🧩 Extensões para VS Code

- **PHP Intelephense** (autocompletar + análise de código)
- **PHP Debug** (depuração com Xdebug)
- **Laravel Snippets / Blade** (caso use Laravel)

### 🐞 Debug com [[Xdebug]]

- Configure no `php.ini`:

```
zend_extension=xdebug
xdebug.mode=debug
xdebug.start_with_request=yes

```

- Use um IDE com suporte (PhpStorm, VS Code + PHP Debug)

---

## 📌 Qual usar em cada cenário?

| Cenário                     | Recomendado                                 |
| --------------------------- | ------------------------------------------- |
| Testes rápidos de scripts   | `php -S localhost:8000` ou `php script.php` |
| Projeto web com HTML e PHP  | XAMPP / Docker                              |
| Ambiente profissional CI/CD | Docker                                      |
| Equipe ou múltiplos devs    | Docker com Compose                          |
| Desenvolvimento Laravel     | Laravel Sail (baseado em Docker)            |