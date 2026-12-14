# gastrohub
Plataforma Colaborativa de Receitas Culinárias — Projeto de Engenharia de Software I (UFAPE 2026.2)

## Sobre o Projeto

O **GastroHub** é uma plataforma colaborativa
de receitas culinárias que permite aos usuários
compartilhar receitas, organizar suas experiências
na cozinha e descobrir novas possibilidades de preparo
de alimentos.

## Funcionalidades previstas

- Cadastro e gerenciamento de usuários;
- Publicação de receitas com ingredientes, quantidades e modo de preparo;
- Organização de receitas por categorias e restrições alimentares;
- Busca de receitas por ingredientes disponíveis;
- Ajuste das quantidades dos ingredientes conforme o número de porções;
- Criação de coleções pessoais de receitas;
- Avaliações e comentários;
- Planejamento de cardápios semanais;
- Geração de listas de compras.

## Tecnologias

### Frontend
- Angular 19
- TypeScript
- Node.js
- npm

### Backend
- Java
- Spring Boot
- Maven

### Ferramentas
- Git 
- GitHub
- GitHub Projects

### Estrutura do Repositório
```text
gastrohub/
├── frontend/
│   ├── src/
│   ├── angular.json
│   └── package.json
│
├── backend/
│   ├── src/
│   ├── pom.xml
│   └── mvnw
│
└── README.md
```
## Como executar o projeto

### Frontend — Angular

Pré-requisitos: Node.js e npm.

Entre no diretório do frontend:

``` 
cd frontend
```
Instale as dependências:

```
npm install
```
Execute a aplicação:

```
npx ng serve
```

Acesse no navegador:

http://localhost:4200/

### Backend — Spring Boot

Pré-requisito: Java JDK compatível com a versão configurada no projeto.

Entre no diretório do backend:

```
cd backend
```

No Windows, execute:

```
mvnw.cmd spring-boot:run
```

No Linux ou macOS, execute:

```
./mvnw spring-boot:run
```
## Equipe
| Integrante | GitHub |
|---|---|
| Erik Nascimento | 1ErikNS |
| Icaro de Souza | Biroeto |
| Katheleen Eduarda | KATHeleen268 |
| Kauã Vinicius | KauaVDSB |
| Pedro Vitor Casé | pedrocase-code |

## Gerenciamento do Projeto

O desenvolvimento será organizado por meio de um quadro Scrum no GitHub Projects, utilizando o template Iterative Development.

Quadro Scrum: https://github.com/orgs/gastrohub-ufape/projects/1

## Informações Acadêmicas

Instituição: Universidade Federal do Agreste de Pernambuco (UFAPE)

Disciplina: Engenharia de Software

Professora: Thaís Alves Burity Rocha

Avaliação: Segunda VA