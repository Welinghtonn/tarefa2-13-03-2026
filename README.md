# tarefa2-13-03-2026

# Sistema de Cadastro de Alunos

## Descrição

Este projeto é uma aplicação web desenvolvida com **Spring Boot** e **Thymeleaf** que permite realizar o cadastro e gerenciamento de alunos.

O sistema implementa um **CRUD completo**, permitindo criar, visualizar, editar e excluir alunos através de uma interface web simples.

A aplicação segue o padrão de arquitetura **MVC (Model-View-Controller)** e utiliza **Spring Data JPA** para persistência de dados.

---

## Funcionalidades

* Cadastrar novos alunos
* Listar todos os alunos cadastrados
* Editar informações de um aluno
* Excluir alunos
* Interface web utilizando Thymeleaf

---

## Tecnologias utilizadas

* Java
* Spring Boot
* Spring Data JPA
* Thymeleaf
* Maven
* HTML / CSS

---

## Estrutura do projeto

```
src/main/java/com/example/alunos

controller
 └── AlunoController.java

model
 └── Aluno.java

repository
 └── AlunoRepository.java

service
 └── AlunoService.java
```

```
src/main/resources

templates
 └── alunos
     ├── lista.html
     └── form.html

static
 └── css
     └── style.css
```

---

## Como executar o projeto

### 1. Clonar o repositório

```
git clone <url-do-repositorio>
```

### 2. Entrar na pasta do projeto

```
cd alunos
```

### 3. Executar a aplicação

No Windows:

```
.\mvnw spring-boot:run
```

Ou rodar diretamente pela IDE executando a classe:

```
AlunosApplication.java
```

### 4. Acessar no navegador

Após iniciar a aplicação, acessar:

```
http://localhost:8080/alunos
```

---

## Autor

Projeto desenvolvido como atividade prática para estudo de **Spring Boot e Thymeleaf**.
