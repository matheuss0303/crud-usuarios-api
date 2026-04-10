# 🚀 API CRUD de Usuários

API REST desenvolvida com Spring Boot para gerenciamento de usuários.

---

## 📌 Funcionalidades

* Criar usuário
* Listar usuários
* Buscar usuário por ID
* Atualizar usuário
* Deletar usuário

---

## 🛠️ Tecnologias

* Java 17
* Spring Boot
* JPA / Hibernate
* Banco H2
* Maven

---

## 📡 Endpoints

| Método | Rota           |
| ------ | -------------- |
| GET    | /usuarios      |
| GET    | /usuarios/{id} |
| POST   | /usuarios      |
| PUT    | /usuarios/{id} |
| DELETE | /usuarios/{id} |

---

## 📥 Exemplo de JSON

```json
{
  "nome": "Matheus",
  "email": "matheus@gmail.com"
}
```

---

## ▶️ Como rodar o projeto

```bash
./mvnw spring-boot:run
```

Acesse no navegador:
http://localhost:8080/usuarios

---

## 👨‍💻 Autor

Matheus Soares da Silva
