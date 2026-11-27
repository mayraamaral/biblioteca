# Sistema de Biblioteca

Trabalho da disciplina de Modelagem de Banco de Dados do curso de Engenharia de Software.

## Objetivo

Organizar o acervo e os empréstimos de uma biblioteca para responder a perguntas do dia a dia: ainda há uma cópia disponível deste livro? Quem retirou determinado exemplar e qual é o prazo de devolução?

## Contribuições da equipe

| Integrante | Contribuição |
|---|---|
| Maria Clara Alfrêdo França dos Santos | Elaborou o diagrama entidade-relacionamento (DER) e Diagrama Lógico-Relacional no brModelo. |
| Samuel Tavares do Nascimento Vieira | Elaborou o [dicionário de dados](#dicionário-de-dados), descrevendo os atributos de cada tabela. |
| Mayra Amaral de Miranda Cunha | Definiu o [esquema relacional do banco de dados](#esquema-relacional) e escreveu o [script de criação das tabelas (DDL)](sql/01-schema.sql). |
| Ana Victória Pereira Santos | Elaborou o relatório do projeto em PDF. |

## Evidências

- [Estrutura do banco](sql/01-schema.sql): a tabela `Emprestimo` vincula o leitor ao exemplar retirado e registra as datas de retirada e de devolução prevista.
- [Dados de demonstração](sql/02-seed.sql): o livro *Sistemas de banco de dados* tem dois exemplares na carga inicial. O de número 104 está emprestado, enquanto o 111 está disponível.
- [Guia da interface](frontend/README.md): traz as instruções para abrir a biblioteca no navegador e explorar os registros. A interface utiliza o mesmo volume e as credenciais do `.env` da raiz.

## Como rodar

Com Docker e Compose instalados e a porta 3306 livre, copie as variáveis do ambiente:

```sh
cp .env.example .env
```

Edite as duas senhas no `.env` antes de subir o banco. Mantenha `MYSQL_DATABASE=biblioteca`, nome usado nos scripts. Não versione o `.env` com as senhas.

```sh
docker compose up -d
docker compose logs -f db
```

Na primeira subida, o MySQL executa `sql/01-schema.sql` e depois `sql/02-seed.sql`. Aguarde o servidor indicar `ready for connections` na porta 3306. Use `Ctrl+C` para sair dos logs; o banco continua rodando.

**Terminal.** Com o usuário `aluno` do exemplo, execute o comando abaixo e digite `MYSQL_PASSWORD` quando o cliente pedir a senha:

```sh
docker exec -it biblioteca-mysql mysql --default-character-set=utf8mb4 -u aluno -p biblioteca
```

**DBeaver.** Crie uma conexão MySQL com host `127.0.0.1`, porta `3306`, banco `biblioteca` e as credenciais `MYSQL_USER` e `MYSQL_PASSWORD` do `.env`. Se o driver mostrar *Public Key Retrieval is not allowed* nessa conexão local, abra **Driver properties**, defina `allowPublicKeyRetrieval=true` e teste novamente.

**Para refazer a carga:** `docker compose down` preserva o volume. Se alguém editar os scripts e precisar testar do zero, os comandos abaixo **apagam os dados locais**, inclusive os inseridos depois da carga, e executam os dois arquivos novamente:

```sh
docker compose down -v
docker compose up -d
```

## Esquema relacional

```plaintext
Autor (id, nome)
Editora (id, nome)
Usuario (id, nome, cpf, telefone, email)
Livro (id, titulo, ano_publicacao, id_editora)
  id_editora referencia Editora (id)
LivroAutor (id_livro, id_autor)
  id_livro referencia Livro (id)
  id_autor referencia Autor (id)
Exemplar (numero_registro, id_livro, status)
  id_livro referencia Livro (id)
Emprestimo (numero_emprestimo, id_exemplar, id_usuario, data_emprestimo, data_devolucao_prevista)
  id_exemplar referencia Exemplar (numero_registro)
  id_usuario referencia Usuario (id)
```
## Decisões de arquitetura
Separamos o cadastro do livro do registro da cópia física: duas pessoas podem retirar o mesmo título se levarem exemplares diferentes. O empréstimo registra o número da cópia e o código do leitor; nome, CPF e contato ficam em `Usuario`.
## Dicionário de dados

**PRI** indica participação na chave primária; **EST**, chave estrangeira; **CAN**, chave candidata alternativa com `UNIQUE`. Os identificadores são informados nos `INSERT`s. Em `LivroAutor`, o par de códigos identifica a linha: um livro pode ter vários autores e cada autor pode aparecer em vários livros.

### Autor

| ATRIBUTO | TIPO | NULO | DESCRIÇÃO | DOMÍNIO | PRI | EST | CAN |
|---|---|---|---|---|---|---|---|
| id | INT | Não | Identificador do autor | Inteiro | X | | |
| nome | VARCHAR(100) | Não | Nome de autoria | Texto de até 100 caracteres | | | |

### Editora

| ATRIBUTO | TIPO | NULO | DESCRIÇÃO | DOMÍNIO | PRI | EST | CAN |
|---|---|---|---|---|---|---|---|
| id | INT | Não | Identificador da editora | Inteiro | X | | |
| nome | VARCHAR(100) | Não | Nome da editora | Texto de até 100 caracteres | | | |

### Usuario

| ATRIBUTO | TIPO | NULO | DESCRIÇÃO | DOMÍNIO | PRI | EST | CAN |
|---|---|---|---|---|---|---|---|
| id | INT | Não | Identificador do leitor | Inteiro | X | | |
| nome | VARCHAR(100) | Não | Nome do leitor | Texto de até 100 caracteres | | | |
| cpf | CHAR(11) | Não | CPF sem pontuação; preserva zeros à esquerda | 11 dígitos | | | X |
| telefone | VARCHAR(15) | Sim | Telefone de contato | Até 15 caracteres | | | |
| email | VARCHAR(100) | Não | Endereço eletrônico do leitor | Até 100 caracteres | | | X |

### Livro

| ATRIBUTO | TIPO | NULO | DESCRIÇÃO | DOMÍNIO | PRI | EST | CAN |
|---|---|---|---|---|---|---|---|
| id | INT | Não | Identificador do livro | Inteiro | X | | |
| titulo | VARCHAR(150) | Não | Título da obra | Texto de até 150 caracteres | | | |
| ano_publicacao | INT | Não | Ano da edição cadastrada | Ano em número inteiro | | | |
| id_editora | INT | Não | Editora da edição | Editora.id | | X | |

### LivroAutor

| ATRIBUTO | TIPO | NULO | DESCRIÇÃO | DOMÍNIO | PRI | EST | CAN |
|---|---|---|---|---|---|---|---|
| id_livro | INT | Não | Livro do vínculo de autoria | Livro.id | X | X | |
| id_autor | INT | Não | Autor do livro | Autor.id | X | X | |

### Exemplar

| ATRIBUTO | TIPO | NULO | DESCRIÇÃO | DOMÍNIO | PRI | EST | CAN |
|---|---|---|---|---|---|---|---|
| numero_registro | INT | Não | Registro da cópia física | Inteiro | X | | |
| id_livro | INT | Não | Livro ao qual a cópia pertence | Livro.id | | X | |
| status | VARCHAR(20) | Não | Situação atual da cópia | Disponível (padrão), Emprestado, Danificado ou Manutenção | | | |

### Emprestimo

| ATRIBUTO | TIPO | NULO | DESCRIÇÃO | DOMÍNIO | PRI | EST | CAN |
|---|---|---|---|---|---|---|---|
| numero_emprestimo | INT | Não | Identificador da retirada | Inteiro | X | | |
| id_exemplar | INT | Não | Cópia retirada | Exemplar.numero_registro | | X | |
| id_usuario | INT | Não | Leitor responsável | Usuario.id | | X | |
| data_emprestimo | DATE | Não | Dia da retirada | Data | | | |
| data_devolucao_prevista | DATE | Não | Prazo para devolver a cópia | Data igual ou posterior à retirada | | | |
