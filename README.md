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
- HTML5: estruturação das páginas.
- CSS3: estilização e organização visual da interface.
- JavaScript: implementação das interações e comunicação com a API.

**Backend:**
- Java 21: linguagem de programação utilizada no desenvolvimento do servidor.
- Spring Boot: framework utilizado para construção da aplicação backend.
- Spring Web MVC: criação dos endpoints da API REST.
- Spring Data JPA: comunicação e persistência dos dados.
- Hibernate: implementação da camada de mapeamento objeto-relacional.
- Jakarta Validation: validação dos dados recebidos.
- Maven: gerenciamento de dependências e construção do projeto.

**Banco de dados:**
- PostgreSQL
- Neon (hospedagem do banco de dados)

**Hospedagem:**
- Render (frontend e backend)

## 5. Estrutura do projeto

```text
Biblioteca-MD/
│
├── index.html
├── catalogo.html
├── leitor.html
├── solicitar-emprestimo.html
├── admin.html
│
├── css/
│   ├── style.css
│   └── admin.css
│
├── js/
│   ├── app.js
│   └── admin.js
│
├── img/
│   └── bibliotecaa.png
│
├── pdf/
│   ├── a-revolucao-dos-bichos.pdf
│   ├── arte-da-guerra.pdf
│   └── meu-livro.pdf
│
└── backend/
    └── biblioteca-api/
        ├── src/
        │   └── main/
        │       ├── java/
        │       │   └── br/com/biblioteca/bibliotecaapi/
        │       │       ├── BibliotecaApiApplication.java
        │       │       ├── controller/
        │       │       │   ├── BookController.java
        │       │       │   └── LoanRequestController.java
        │       │       ├── entity/
        │       │       │   ├── Book.java
        │       │       │   └── LoanRequest.java
        │       │       ├── repository/
        │       │       ├── service/
        │       │       └── config/
        │       │
        │       └── resources/
        │           └── application.properties
        │
        ├── pom.xml
        └── Dockerfile
```

**Descrição das pastas e arquivos:**

- css/: contém os arquivos responsáveis pela aparência das páginas.
- js/: contém os scripts responsáveis pelas funcionalidades do frontend e pela comunicação com o backend.
- img/: armazena as imagens utilizadas no sistema.
- pdf/: armazena os arquivos de livros disponibilizados para leitura digital.
- backend/: contém a aplicação desenvolvida em Java com Spring Boot.
- controller/: define os endpoints responsáveis por receber as requisições da aplicação.
- entity/: contém as classes que representam as entidades armazenadas no banco de dados.
- repository/: realiza as operações de acesso e consulta aos dados.
- service/: concentra as regras de negócio do sistema.
- README.md: documentação do projeto.

## 6. Instruções de execução

### Pré-requisitos

Para executar o projeto localmente, é necessário possuir:

- Git;
- Java JDK 21;
- Maven;
- Python 3 (para disponibilizar o frontend por meio de um servidor local);
- Acesso a um banco de dados PostgreSQL.

### 1. Clonar o repositório

Abra o terminal e execute:

```bash
git clone https://github.com/Victorndias/Biblioteca-MD.git
```

Entre na pasta do projeto:

```bash
cd Biblioteca-MD
```

### 2. Configurar e executar o backend

Entre na pasta da API:

```bash
cd backend/biblioteca-api
```

Configure as variáveis de ambiente necessárias para a conexão com o banco de dados PostgreSQL:

```bash
export DB_URL="jdbc:postgresql://SEU_HOST:5432/biblioteca_municipal?sslmode=require"
export DB_USERNAME="SEU_USUARIO"
export DB_PASSWORD="SUA_SENHA"
```

Substitua os valores de exemplo pelos dados de conexão do banco de dados.

Em seguida, execute a aplicação:

```bash
mvn spring-boot:run
```

Após a inicialização, a API estará disponível localmente em:

```text
http://localhost:8080
```

### 3. Executar o frontend

Abra outro terminal, retorne à pasta principal do projeto e execute:

```bash
python3 -m http.server 5500
```

Acesse o endereço abaixo pelo navegador:

```text
http://localhost:5500
```

A página inicial do sistema será exibida.

**Observação:** na configuração atual, o frontend está preparado para consumir a API hospedada no Render. Para executar frontend e backend totalmente em ambiente local, é necessário ajustar os endereços da API nos arquivos JavaScript para apontarem para `http://localhost:8080`.

## 7. Link
https://biblioteca-municipal-digital.onrender.com/

## 8. Integrantes da equipe

- Geovana Caetano da Silva
- Ilaedna Delmiro Silva
- João Victor Nunes Dias
- Maria Fernanda Maia Pinheiro
- Raimundo Nonato Maia

## 9. Status atual do desenvolvimento

O projeto encontra-se em uma versão funcional, com as principais funcionalidades implementadas e disponibilizadas para demonstração.

Atualmente, o sistema possui frontend desenvolvido em HTML, CSS e JavaScript, backend desenvolvido em Java com Spring Boot e banco de dados PostgreSQL hospedado na plataforma Neon.

O frontend e o backend estão hospedados separadamente na plataforma Render, enquanto o banco de dados permanece em um serviço externo. A comunicação entre as partes ocorre por meio de requisições HTTP utilizando uma API REST.

Foram realizados testes manuais e simples para verificar o funcionamento das principais operações do sistema, como consulta ao catálogo, acesso aos livros digitais e solicitações de empréstimo. Não foram realizados testes complexos de carga, estresse ou segurança aprofundada, considerando o escopo acadêmico e as limitações dos planos gratuitos de hospedagem utilizados.

**Limitações atuais:**
- A hospedagem gratuita possui recursos limitados e pode apresentar lentidão ou demora na primeira requisição após períodos de inatividade.
- O sistema ainda não possui autenticação e controle de acesso para proteger o painel administrativo.
- Não foi implementada uma estrutura abrangente de testes automatizados.
- O sistema não foi submetido a testes de grande volume de usuários simultâneos.

Como possíveis melhorias futuras, destacam-se a implementação de autenticação para administradores, a inclusão de estatísticas de utilização do acervo e a disponibilização de audiolivros.

Dessa forma, o projeto atende ao objetivo de apresentar uma solução digital funcional para consulta ao acervo e gerenciamento básico de empréstimos, mantendo possibilidades de evolução e aprimoramento.
