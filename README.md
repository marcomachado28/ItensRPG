# 🎮 RPG Itens – API REST

## 📌 Sobre o projeto

O **RPG Itens** é uma API REST desenvolvida em Java com Spring Boot, com o objetivo de cadastrar, consultar, atualizar e excluir itens de um jogo de RPG.

Cada item possui informações como nome, raridade, preço e nível mínimo necessário para utilização.

## 🚀 Tecnologias utilizadas

- Java 17
- Spring Boot
- Spring Web MVC
- Spring Data JPA
- Bean Validation
- Banco de dados H2
- Maven
- Git e GitHub

## ⚙️ Funcionalidades

- Cadastrar novos itens.
- Listar todos os itens cadastrados.
- Buscar um item pelo seu ID.
- Atualizar informações de um item.
- Excluir um item.
- Validar os dados informados no cadastro e na atualização.

## 📂 Estrutura do projeto

```text
rpg-itens/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── rpg_itens/
│   │   │       ├── model/
│   │   │       │   └── Item.java
│   │   │       ├── repository/
│   │   │       │   └── ItemRepository.java
│   │   │       ├── controller/
│   │   │       │   └── ItemController.java
│   │   │       └── RpgItensApplication.java
│   │   └── resources/
│   │       └── application.properties
│   └── test/
├── pom.xml
├── mvnw
├── mvnw.cmd
└── README.md
```

## 🔗 Endpoints da API

| Método HTTP | Endpoint | Descrição |
|---|---|---|
| GET | `/api/itens` | Lista todos os itens |
| GET | `/api/itens/{id}` | Busca um item pelo ID |
| POST | `/api/itens` | Cadastra um novo item |
| PUT | `/api/itens/{id}` | Atualiza um item |
| DELETE | `/api/itens/{id}` | Exclui um item |

## 📝 Exemplo de cadastro

Para cadastrar um item, envie uma requisição POST para `/api/itens` com o seguinte JSON:

```json
{
  "nome": "Espada de Fogo",
  "raridade": "Lendário",
  "preco": 1500.0,
  "nivelMinimo": 10
}
```

## ▶️ Como executar o projeto

1. Clone o repositório:

```bash
git clone URL_DO_SEU_REPOSITORIO
```

2. Entre na pasta do projeto:

```bash
cd rpg-itens
```

3. Execute o projeto pelo Maven Wrapper:

```bash
.\mvnw.cmd spring-boot:run
```

4. A API estará disponível em:

```text
http://localhost:8080
```

## 🗄️ Banco de dados

O projeto utiliza o banco de dados H2 em memória.

Para acessar o console do banco, utilize:

```text
http://localhost:8080/h2-console
```

Configurações:
- JDBC URL: `jdbc:h2:mem:rpgdb`
- User Name: `sa`
- Password: deixe em branco.

## 👨‍💻 Desenvolvimento

Projeto desenvolvido com o objetivo de praticar conceitos de programação Java, desenvolvimento de APIs REST, persistência de dados e operações CRUD.

---

**RPG Itens – Projeto de estudos em Java e Spring Boot.**
