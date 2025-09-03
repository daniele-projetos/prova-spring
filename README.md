# 🚀 API RESTFull - Cadastro de Leads  

> API desenvolvida para o **cadastro de leads** durante a **Semana Nacional de Ciência e Tecnologia**, aplicando **padrões REST** e boas práticas de desenvolvimento.  
> Projeto guiado pelo professor especialista **Rômulo C. Silvestre** e construído de forma colaborativa nas disciplinas de **Teste de Software**, **Implementação de Sistemas** e **Modelagem de Sistemas** do **SENAI**.  

---

## 📛 Badges do Projeto  

![Java](https://img.shields.io/badge/Java-17-orange?logo=java&logoColor=white)  
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x-brightgreen?logo=springboot&logoColor=white)  
![Hibernate](https://img.shields.io/badge/Hibernate-JPA-yellow?logo=hibernate)  
![Flyway](https://img.shields.io/badge/Flyway-Migrations-red?logo=flyway)  
![MySQL](https://img.shields.io/badge/MySQL-8-blue?logo=mysql&logoColor=white)  
![Maven](https://img.shields.io/badge/Maven-3.8+-C71A36?logo=apachemaven&logoColor=white)  
![GitHub](https://img.shields.io/badge/GitHub-Repo-black?logo=github)  

---

## 🛠️ Tecnologias Utilizadas  

<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/java/java-original.svg" width="30"/> **Java 17**  
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/spring/spring-original.svg" width="30"/> **Spring Boot**  
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/hibernate/hibernate-plain.svg" width="30"/> **Hibernate / JPA**  
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/mysql/mysql-original.svg" width="30"/> **MySQL**  
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/git/git-original.svg" width="30"/> **Git / GitHub**  
🐦 **Flyway** (migração de banco de dados)  

---

## 📂 Estrutura do Projeto  

```bash
📦 api-leads
 ┣ 📂 src
 ┃ ┣ 📂 main
 ┃ ┃ ┣ 📂 java/br/com/seuprojeto
 ┃ ┃ ┃ ┣ 📂 controller   # Endpoints REST
 ┃ ┃ ┃ ┣ 📂 service      # Regras de negócio
 ┃ ┃ ┃ ┣ 📂 repository   # JPA Repositories
 ┃ ┃ ┃ ┗ 📂 model        # Entidades
 ┃ ┃ ┗ 📂 resources
 ┃ ┃    ┣ 📜 application.properties
 ┃ ┃    ┗ 📂 db/migration (Flyway)
 ┗ 📜 pom.xml
⚡ Como Executar a API
🔧 Pré-requisitos
Java 17+

Maven 3.8+

MySQL 8+

📥 Clonar o Repositório
bash
Copiar código
git clone https://github.com/seu-usuario/api-leads.git
cd api-leads
⚙️ Configurar o Banco de Dados
No MySQL, crie o banco:

sql
Copiar código
CREATE DATABASE leads_api;
Configure o arquivo application.properties:

properties
Copiar código
spring.datasource.url=jdbc:mysql://localhost:3306/leads_api
spring.datasource.username=seu_usuario
spring.datasource.password=sua_senha

spring.jpa.hibernate.ddl-auto=validate
spring.jpa.show-sql=true
spring.flyway.enabled=true
▶️ Rodar a API
Via Maven:

bash
Copiar código
mvn spring-boot:run
Ou gerando o .jar:

bash
Copiar código
mvn clean package
java -jar target/api-leads-0.0.1-SNAPSHOT.jar
🌐 Endpoints Principais
➕ Criar Lead
http
Copiar código
POST /leads
Content-Type: application/json

{
  "nome": "Maria Silva",
  "email": "maria@email.com",
  "telefone": "11999999999",
  "cpf": "12345678901"
}
📋 Listar Leads
http
Copiar código
GET /leads
🔎 Buscar Lead por ID
http
Copiar código
GET /leads/{id}
✅ Testes
Os testes foram implementados com JUnit e Spring Boot Test para garantir a qualidade da API.

Rodar os testes:

bash
Copiar código
mvn test
📊 Demonstração Rápida (via cURL)
bash
Copiar código
# Criar um Lead
curl -X POST http://localhost:8080/leads \
  -H "Content-Type: application/json" \
  -d '{"nome": "João Silva", "email": "joao@email.com", "telefone": "11999998888", "cpf": "12345678900"}'

# Listar Leads
curl http://localhost:8080/leads
👨‍💻 Autor
Projeto desenvolvido por alunos do SENAI, sob orientação do professor Rômulo C. Silvestre.

💡 Este projeto foi pensado para consolidar conhecimentos em modelagem, implementação e testes de software, servindo também como portfólio profissional.

⭐ Contribuição
Contribuições são bem-vindas!

Abra uma issue

Envie um pull request

Se este projeto foi útil, deixe uma ⭐ no repositório!

yaml
Copiar código

---

---

## 📬 Contato  

Você pode me encontrar em:  

- 🌐 [GitHub](https://github.com/daniele-projetos)  
- 💼 [LinkedIn](https://www.linkedin.com/in/daniele-ti)  

