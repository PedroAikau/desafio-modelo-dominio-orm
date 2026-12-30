# Sistema EVENTO — Modelo de Domínio e ORM

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=spring-boot&logoColor=white)
![H2 Database](https://img.shields.io/badge/H2_Database-004080?style=for-the-badge&logo=databricks&logoColor=white)

Projeto desenvolvido como desafio do módulo **Back end** (capítulo *Modelo de domínio e ORM*) da **Formação Desenvolvedor Moderno** da [DevSuperior](https://devsuperior.com.br).

O objetivo é implementar um modelo conceitual em **Java com Spring Boot**, utilizando mapeamento objeto-relacional (JPA/Hibernate) e realizando o povoamento inicial (*seeding*) do banco de dados **H2** conforme a especificação proposta.

---

## Sobre o Sistema

O **Sistema EVENTO** gerencia as informações dos participantes e das atividades de um evento acadêmico (como palestras, cursos e oficinas práticas):

* **Participante:** Possui `id`, `nome` e `email`, podendo estar inscrito em uma ou mais atividades.
* **Atividade:** Possui `id`, `nome`, `descricao` e `preco`. Pertence a uma categoria e é dividida em um ou mais blocos de horários.
* **Categoria:** Classifica as atividades (ex.: *Curso*, *Oficina*).
* **Bloco:** Armazena os horários de `inicio` e `fim` (`Instant`) de cada atividade.

### Relacionamentos

* `Categoria` **1 — \*** `Atividade`
* `Atividade` **1 — 1..\*** `Bloco`
* `Participante` **\* — 1..\*** `Atividade`

---

## Tecnologias Utilizadas

* **Java** (versão utilizada no projeto, ex.: Java 21)
* **Spring Boot** (Spring Data JPA)
* **Hibernate** (ORM)
* **H2 Database** (banco de dados em memória para testes e validação)
* **Maven** (gerenciador de dependências)

---

## Dados de Seeding (Povoamento Inicial)

A base de dados é populada automaticamente ao iniciar a aplicação com os seguintes registros:

### Categorias
| ID | Descrição |
| :---: | :--- |
| 1 | Curso |
| 2 | Oficina |

### Atividades
| ID | Nome | Descrição | Preço (R$) | Categoria |
| :---: | :--- | :--- | :---: | :---: |
| 1 | Curso de HTML | Aprenda HTML de forma prática | 80.00 | Curso |
| 2 | Oficina de Github | Controle versões de seus projetos | 50.00 | Oficina |

### Blocos de Horário
| ID | Início | Fim | Atividade |
| :---: | :--- | :--- | :---: |
| 1 | 25/09/2017 08:00:00 | 25/09/2017 11:00:00 | Curso de HTML |
| 2 | 25/09/2017 14:00:00 | 25/09/2017 18:00:00 | Oficina de Github |
| 3 | 26/09/2017 08:00:00 | 26/09/2017 11:00:00 | Oficina de Github |

### Participantes
| ID | Nome | Email | Atividades |
| :---: | :--- | :--- | :--- |
| 1 | José Silva | `jose@gmail.com` | Curso de HTML, Oficina de Github |
| 2 | Tiago Faria | `tiago@gmail.com` | Curso de HTML |
| 3 | Maria do Rosário | `maria@gmail.com` | Curso de HTML, Oficina de Github |
| 4 | Teresa Silva | `teresa@gmail.com` | Oficina de Github |

---

## Como Executar o Projeto

### Pré-requisitos
* **Java JDK** instalado
* **Maven** (ou utilizar o wrapper `./mvnw` incluído no projeto)

### Passo a passo

1. Clone este repositório:
   ```bash
   git clone [https://github.com/seu-usuario/nome-do-repositorio.git](https://github.com/seu-usuario/nome-do-repositorio.git)