# 🦸 Superheroes Database - Consultas SQL

Projeto desenvolvido para a disciplina de Banco de Dados da UNINASSAU.

Esta foi uma das minhas primeiras atividades utilizando SQL para realizar consultas em um banco de dados relacional.

O objetivo foi aprender como recuperar informações armazenadas em tabelas utilizando comandos básicos de consulta e filtragem.

---

# 📚 Conceitos Praticados

Durante esta atividade foram utilizados os seguintes conceitos:

- SELECT
- WHERE
- LIKE
- IN
- OR
- Filtragem de registros
- Seleção de colunas específicas
- Busca por padrões de texto

---

# 🗄️ Base de Dados

A atividade utiliza uma tabela chamada:

```sql
superhero
```

Esta tabela armazena informações sobre super-heróis e suas respectivas editoras.

Exemplos de campos utilizados:

- superhero_name
- publisher_id

---

# 📂 Estrutura do Projeto

```text
Questão 1.sql
Questão 2.sql
Questão 3.sql
Questão 4.sql
Questão 5.sql
Questão 6.sql
README.md
```

Cada arquivo contém a solução de uma questão proposta na atividade.

---

# Questão 1 - Listar todos os registros

Consulta:

```sql
SELECT *
FROM superhero;
```

Objetivo:

Exibir todos os dados da tabela.

Conceito utilizado:

- SELECT *
- Visualização completa da tabela

Resultado esperado:

Retornar todos os super-heróis cadastrados no banco de dados.

---

# Questão 2 - Exibir colunas específicas

Consulta:

```sql
SELECT superhero_name, publisher_id
FROM superhero;
```

Objetivo:

Exibir apenas o nome do herói e sua editora.

Conceito utilizado:

- Seleção de colunas específicas

Resultado esperado:

Uma lista contendo somente os campos escolhidos.

---

# Questão 3 - Filtrar por editora

Consulta:

```sql
SELECT *
FROM superhero
WHERE publisher_id = 1;
```

Objetivo:

Exibir apenas os heróis pertencentes à editora de ID 1.

Conceito utilizado:

- WHERE

Resultado esperado:

Somente registros cujo publisher_id seja igual a 1.

---

# Questão 4 - Buscar por padrão de texto

Consulta:

```sql
SELECT *
FROM superhero
WHERE superhero_name LIKE 'S%';
```

Objetivo:

Encontrar heróis cujo nome começa com a letra S.

Conceito utilizado:

- LIKE
- Wildcards (%)

Explicação:

```text
S%
```

Significa:

- Começa com S
- Pode possuir qualquer sequência de caracteres depois

Exemplos:

- Superman
- Supergirl
- Spawn

---

# Questão 5 - Filtrar múltiplos valores

Consulta:

```sql
SELECT *
FROM superhero
WHERE publisher_id IN (1, 2, 3);
```

Objetivo:

Buscar heróis pertencentes às editoras 1, 2 ou 3.

Conceito utilizado:

- IN

Explicação:

O operador IN funciona como vários OR agrupados.

Exemplo:

```sql
publisher_id = 1
OR publisher_id = 2
OR publisher_id = 3
```

---

# Questão 6 - Utilizar múltiplas condições

Consulta:

```sql
SELECT *
FROM superhero
WHERE publisher_id = 1
OR superhero_name LIKE '%B';
```

Objetivo:

Retornar:

- Heróis da editora 1
OU
- Heróis cujo nome termina com a letra B

Conceitos utilizados:

- WHERE
- OR
- LIKE

Explicação:

```text
%B
```

Significa:

- Qualquer sequência de caracteres
- Terminando com a letra B

Exemplos:

- FlashB
- HeroB

---

# 🎯 Aprendizados

Esta atividade foi importante para compreender:

- Como consultar informações em bancos de dados.
- Como filtrar registros específicos.
- Como selecionar apenas os dados necessários.
- Como utilizar operadores lógicos.
- Como realizar buscas por padrões de texto.

Esses conceitos serviram como base para estudos posteriores envolvendo modelagem de dados, relacionamentos entre tabelas, APIs com banco de dados e utilização de ORMs.

---

# 🚀 Evolução

Após esta atividade, passei a trabalhar com tecnologias mais avançadas envolvendo banco de dados, incluindo:

- MySQL
- SQLite
- Sequelize
- Node.js
- APIs REST
- Relacionamentos entre tabelas
- Migrations
- Eager Loading

---

# 👨‍💻 Autor

Denisson Victor S. Santana

Curso: Análise e Desenvolvimento de Sistemas  
Instituição: UNINASSAU

Projeto acadêmico desenvolvido para fins de aprendizagem.
