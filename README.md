# ATV_sqlinjection_otho_luiz
Projeto de vunerabilidades de slq injection


# Correção de Vulnerabilidades SQL Injection

## Integrantes da Dupla

* luiz tadeu becari dias da silva
* otho oliver ribeiro

---

# Sobre o Projeto

Este projeto foi desenvolvido para a disciplina de Segurança no Desenvolvimento de Aplicações.

O objetivo da atividade foi identificar e corrigir vulnerabilidades de SQL Injection.

Foram selecionadas 3 telas vulneráveis para análise, correção e documentação.

---

# Vulnerabilidades Corrigidas

## 1. Tela de Login

### Vulnerabilidade Encontrada

A tela de login realizava consultas SQL utilizando concatenação direta de strings com os dados informados pelo usuário.

Exemplo vulnerável:

```sql
SELECT * FROM usuarios WHERE login = '" + login + "' AND senha = '" + senha + "'
```

Esse tipo de implementação permitia ataques de SQL Injection, como:

```sql
' OR '1'='1
```

Com isso, um invasor poderia autenticar sem possuir credenciais válidas.

### Correção Aplicada

Foi utilizada consulta parametrizada (Prepared Statement / Parameterized Query), impedindo que comandos SQL fossem interpretados como parte da consulta.

Exemplo corrigido:

```sql
SELECT * FROM usuarios WHERE login = ? AND senha = ?
```

Além disso, os dados passaram a ser enviados como parâmetros separados.

---

## 2. Tela de Busca de Usuários

### Vulnerabilidade Encontrada

A busca utilizava concatenação direta do valor digitado pelo usuário.

Exemplo vulnerável:

```sql
SELECT * FROM usuarios WHERE nome = '" + nome + "'
```

Isso permitia manipulação da consulta SQL.

### Correção Aplicada

A consulta foi substituída por uma versão parametrizada.

Exemplo:

```sql
SELECT * FROM usuarios WHERE nome = ?
```

Dessa forma, o valor informado é tratado apenas como dado.

---

## 3. Tela de Cadastro / Exclusão / Consulta

### Vulnerabilidade Encontrada

A aplicação utilizava entradas do usuário diretamente nas instruções SQL.

Exemplo vulnerável:

```sql
DELETE FROM usuarios WHERE id = " + id
```

Um atacante poderia modificar a consulta e afetar outros registros do banco de dados.

### Correção Aplicada

Foi implementado o uso de parâmetros preparados.

Exemplo:

```sql
DELETE FROM usuarios WHERE id = ?
```

Também foram adicionadas validações básicas nos dados recebidos.

---

# Técnicas Utilizadas na Correção

* Prepared Statements
* Parameterized Queries
* Validação básica de entradas
* Organização do código
* Comentários explicativos

---


# Como Executar o Projeto Localmente

## Passos

### 1. Clonar o repositório

```bash
git clone https://github.com/OORibeiro/ATV_sqlinjection_otho_luiz
```

### 2. Acessar a pasta

```bash
cd slqinjection
```

### 3. Configurar o banco de dados

1. Abrir o phpMyAdmin.

2. Criar um banco de dados com o nome:

sql
CREATE DATABASE aula_sql_injection;

3.
Importar o arquivo .sql disponibilizado no projeto.

### 4. Executar o projeto

Exemplo:

```bash
npm install
npm start
```
---

# Resultado

Após as correções:

* As consultas SQL deixaram de aceitar comandos injetados;
* O sistema ficou mais seguro contra ataques de SQL Injection;
* O código ficou mais organizado e legível.

---

# Observações

Este projeto possui finalidade acadêmica e foi desenvolvido apenas para estudo de vulnerabilidades e técnicas de correção.
