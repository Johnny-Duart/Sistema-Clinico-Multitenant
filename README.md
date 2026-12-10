# 🏥 Sistema Clínico Multi-Tenant

Plataforma de agendamento para clínicas (Dermatologia e Odontologia) em que **uma única API atende várias clínicas com os dados isolados entre si**. O paciente agenda pela página pública, e profissionais e recepção atendem por um painel próprio de cada clínica.

<!-- TODO: link do deploy + print da tela de agendamento -->

![Django](https://img.shields.io/badge/Django-6.0-092E20?logo=django&logoColor=white)
![DRF](https://img.shields.io/badge/DRF-3.17-red?logo=django&logoColor=white)
![React](https://img.shields.io/badge/React-18.3-61DAFB?logo=react&logoColor=black)
![JWT](https://img.shields.io/badge/Auth-SimpleJWT-black?logo=jsonwebtokens)

## O que ele faz

- **Agendamento público:** o paciente escolhe dia e horário, e a conta dele é criada na mesma requisição, já com os tokens JWT
- **Horários livres calculados na hora:** a API monta os slots a partir do horário de funcionamento (8h às 18h) e da duração da consulta (20 min na Dermatologia, 40 min na Odontologia), descartando os já ocupados e os que já passaram
- **Sem agendamento duplicado, mesmo com requisições simultâneas:** o banco garante um único agendamento ativo por horário (`UniqueConstraint` parcial), e a API responde 409 Conflict
- **Painel por clínica:** profissional e recepção veem só a fila, os pacientes e as métricas da própria clínica
- **Portal do paciente:** consultas agendadas e cancelamento

## Decisões técnicas

**Multi-tenancy por coluna.** Banco único, com `Paciente`, `Agendamento` e `Usuario` ligados a uma `Clinica`. É mais simples de migrar e consultar do que um schema por clínica quando há poucas clínicas.

**A clínica vem do token, nunca da requisição.** O back-end ignora qualquer `clinica_id` enviado no corpo e usa a clínica do usuário autenticado. Tentar ler ou alterar um registro de outra clínica retorna 404, sem confirmar que ele existe (proteção contra IDOR/BOLA).

**Fail-closed.** Um usuário sem clínica vinculada recebe `queryset.none()`, e não a base inteira.

**Outras validações:**
- Um profissional não consegue vincular um paciente de outra clínica (validação no serializer)
- No agendamento público, se o e-mail já tem conta, a senha é conferida antes de associar a consulta
- Dados pessoais dos pacientes só são acessíveis pela equipe da clínica (403 para pacientes)
- Proteção contra abuso no cálculo de slots

## Testes

36 testes automatizados:

| App | Testes | O que cobrem |
|---|---|---|
| Agendamentos | 20 | Isolamento entre clínicas, tentativas de IDOR, cancelamento, portal do paciente, horário único (banco e API) |
| Pacientes | 6 | Isolamento, bloqueio de pacientes comuns, fail-closed |
| Clínicas | 6 | Horário ocupado (409), corrida simulada no agendamento público, tomada de conta, abuso no cálculo de slots |
| Usuários | 4 | Autenticação, `/me` e cadastro |

```bash
cd backend
poetry run python manage.py test
```

## Como rodar

**Pré-requisitos:** Python 3.12+, Node.js 18+.

```bash
# Back-end (porta 8000)
cd backend
poetry install                       # ou: pip install -r requirements.txt
poetry run python manage.py migrate
poetry run python manage.py seed_data
poetry run python manage.py runserver

# Front-end (porta 5173), em outro terminal
cd Recep
npm install
npm run frontend
```

Abra `http://localhost:5173`.

### Contas de demonstração (criadas pelo `seed_data`)

| Perfil | Usuário | Senha |
|---|---|---|
| Profissional Dermatologia | `dermato` | `dermato123` |
| Profissional Odontologia | `odonto` | `odonto123` |
| Recepção Dermatologia | `recep_dermato` | `recep123` |
| Recepção Odontologia | `recep_odonto` | `recep123` |
| Admin geral | `admin` | `admin123` |
| Paciente | `paciente` | `paciente123` |

A tela de login tem botões para preencher essas contas com um clique.

## Principais endpoints

| Método | Rota | Descrição |
|---|---|---|
| GET | `/api/clinicas/{slug}/horarios-disponiveis/?data=AAAA-MM-DD` | Horários livres do dia |
| POST | `/api/clinicas/{slug}/agendar/` | Agendamento público com criação de conta |
| GET | `/api/agendamentos/` | Agendamentos da clínica do usuário logado |
| GET | `/api/agendamentos/meus/` | Agendamentos do paciente logado |
| POST | `/api/agendamentos/{id}/cancelar/` | Cancela um agendamento |
| PATCH | `/api/agendamentos/{id}/status/` | `agendado` → `confirmado` → `realizado` |
| POST | `/api/token/` | Login (JWT access e refresh) |

## Stack

**Back-end:** Python, Django 6, Django REST Framework, SimpleJWT · **Banco:** SQLite em desenvolvimento, com suporte a PostgreSQL · **Front-end:** React 18, Vite, React Router, Axios (com renovação automática do token)

## Equipe

Projeto desenvolvido em dupla:

- **Jonathan Duarte** ([GitHub](https://github.com/Johnny-Duart) · [LinkedIn](https://www.linkedin.com/in/johnny-duart/)): back-end (API, modelagem, multi-tenancy, motor de horários, segurança e testes) e integração do front-end com a API
- **Ramon Nogueira** ([GitHub](https://github.com/RamonNogueira83) · [LinkedIn](https://www.linkedin.com/in/ramon-nogueira-98a1a6404/)): ideia do projeto e criação do front-end
