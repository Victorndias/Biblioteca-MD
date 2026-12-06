# Biblioteca Municipal Digital

## 1. Objetivo do sistema

O projeto Biblioteca Municipal Digital tem como objetivo facilitar o gerenciamento de uma biblioteca municipal, centralizando as informações sobre o acervo e permitindo o controle de livros, solicitações de empréstimos e devoluções. Além disso, busca facilitar o acesso dos usuários às obras digitais.

## 2. Descrição do problema

O gerenciamento de bibliotecas pode envolver processos manuais, como o registro de empréstimos, devoluções e informações sobre os livros. Essas atividades dificultam a organização dos dados, sua atualização e o acompanhamento das obras disponíveis.

Diante desse cenário, o sistema foi desenvolvido para digitalizar parte desses processos, centralizando as informações e facilitando as atividades de gerenciamento da biblioteca.

## 3. Principais funcionalidades

- Cadastro, consulta, edição e exclusão de livros.
- Consulta ao catálogo de livros.
- Pesquisa e filtragem de obras por categoria e disponibilidade.
- Solicitação de empréstimos de livros físicos.
- Geração de protocolo para solicitações de empréstimo.
- Aprovação e rejeição de solicitações.
- Registro de devoluções.
- Acesso à leitura de obras digitais disponíveis no sistema.

## 4. Tecnologias utilizadas

**Frontend:**
- HTML
- CSS
- JavaScript

**Backend:**
- Java
- Spring Boot

**Banco de dados:**
- PostgreSQL
- Neon (hospedagem do banco de dados)

**Hospedagem:**
- Render (frontend e backend)

## 5. Estrutura do projeto

```text
Biblioteca-MD/
├── backend/
│   └── biblioteca-api/
├── CSS/
├── imagem/
├── js/
├── pdf/
├── admin.html
├── catalogo.html
├── index.html
├── leitor.html
├── solicitar-emprestimo.html
└── README.md
```

**Descrição das pastas e arquivos:**

- `backend/biblioteca-api/`: contém a API desenvolvida em Java com Spring Boot.
- `CSS/`: contém os arquivos responsáveis pela estilização das páginas.
- `imagem/`: armazena as imagens utilizadas no sistema.
- `js/`: contém os arquivos JavaScript responsáveis pelas funcionalidades e interações.
- `pdf/`: armazena os arquivos PDF das obras digitais.
- `admin.html`: página do painel administrativo.
- `catalogo.html`: página de consulta ao catálogo de livros.
- `index.html`: página inicial do sistema.
- `leitor.html`: página destinada à leitura das obras digitais.
- `solicitar-emprestimo.html`: página para solicitação de empréstimos.
- `README.md`: documentação do projeto.

## 6. Instruções de execução

**Frontend:**

1. Clone o repositório:

```bash
git clone https://github.com/Victorndias/Biblioteca-MD.git
```

2. Entre na pasta do projeto:

```bash
cd Biblioteca-MD
```

3. Abra o arquivo `index.html` no navegador ou utilize uma extensão como Live Server no Visual Studio Code.

**Backend:**

1. Abra a pasta `backend/biblioteca-api` em uma IDE compatível com Java e Spring Boot.
2. Configure as variáveis de ambiente necessárias para a conexão com o banco de dados:
   - `DB_URL`
   - `DB_USERNAME`
   - `DB_PASSWORD`
3. Execute a aplicação Spring Boot.

**Observação:** para utilizar as funcionalidades que dependem da API e do banco de dados, é necessário que o backend esteja em execução e conectado ao PostgreSQL.

## 7. Link do protótipo

[INSERIR AQUI O LINK DO SISTEMA OU PROTÓTIPO]

## 8. Integrantes da equipe

- Geovana Caetano da Silva
- Ilaedna Delmiro Silva
- João Victor Nunes Dias
- Maria Fernanda Maia Pinheiro
- Raimundo Nonato Maia

## 9. Status atual do desenvolvimento

O projeto possui uma versão inicial do MVP, com interface web, API e banco de dados integrados. As funcionalidades principais de gerenciamento do acervo, solicitação de empréstimos, aprovação de solicitações e registro de devoluções foram implementadas.

O sistema está hospedado no Render, com o banco de dados PostgreSQL na plataforma Neon. Ainda existem melhorias a serem realizadas, especialmente relacionadas à segurança e ao controle de acesso dos usuários.
