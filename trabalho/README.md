# WhoBuilder

WhoBuilder e uma aplicacao web em PHP + MySQL para explorar componentes de PC, comparar produtos, criar builds personalizadas e gerir suporte ao utilizador.

## Funcionalidades principais

- Catalogo de componentes por categoria
- Comparacao de produtos lado a lado
- Criacao e gestao de builds por utilizador
- Autenticacao, perfil e area pessoal
- Sistema de tickets de suporte
- Painel de administracao

## Tecnologias

- PHP
- MySQL
- JavaScript
- CSS
- JSON para dados locais de catalogo e precos

## Estrutura do projeto

- `api/`: endpoints para autenticacao, builds, suporte e administracao
- `assets/`: CSS, JavaScript, imagens e icones
- `config/`: sessao, acessos e configuracao local
- `data/`: catalogo e precos em JSON
- `docs/`: notas e documentacao do projeto
- `lib/`: logica reutilizavel
- `mysql/`: ligacao e scripts da base de dados
- `pages/` e `paginas/`: paginas do site
- `partials/`: cabecalho, modal de autenticacao e outros fragmentos

## Como executar localmente

1. Coloca o projeto em `C:\wamp64\www\tentativa3`
2. Inicia o Apache e o MySQL no WAMP
3. Copia `config/local.example.php` para `config/local.php` se quiseres definir a password local do owner
4. Abre `http://127.0.0.1/tentativa3/`
5. A base de dados e criada automaticamente no primeiro acesso, ou pode ser importada a partir de `mysql/schema.sql`

## Base de dados

- Host: `127.0.0.1`
- Porta: `3306`
- Base de dados: `tentativa3`
- Utilizador: `root`
- Password: vazia

## Nota para Git e GitHub

O projeto inclui um `.gitignore` para evitar subir ficheiros temporarios e a configuracao local privada. O ficheiro `config/local.php` nao deve ser versionado.
