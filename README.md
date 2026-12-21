# Oficina — Sistema de Gestão

Sistema de gestão para oficina mecânica, desenvolvido para centralizar informações de clientes, veículos, ordens de serviço, peças, serviços e pagamentos.

O projeto será desenvolvido inicialmente como um MVP, priorizando as funcionalidades essenciais para a operação da oficina, com uma arquitetura preparada para evoluções futuras.

## 1. Tecnologias

### Frontend
- React
- TypeScript
- Vite
- Material UI (MUI)
- React Router
- TanStack Query
- Axios
- React Hook Form
- Zod

### Backend
- Python
- Django
- Django REST Framework
- PostgreSQL
- Django ORM

### Ferramentas e qualidade
- Git e GitHub
- npm
- pip
- ESLint e Prettier
- Ruff
- Vitest
- React Testing Library
- Django Test Framework
- DRF APIClient
- drf-spectacular

## 2. Arquitetura

O projeto utiliza a arquitetura de **monólito modular**, organizado em um monorepositório.

Frontend e backend ficam no mesmo repositório, mas possuem estruturas, dependências e responsabilidades próprias.

A comunicação acontece por meio de uma API REST, utilizando HTTP e JSON.

O frontend não acessa diretamente o banco de dados. Todas as operações passam pelo backend, que concentra as regras de negócio e a comunicação com o PostgreSQL.

## 3. Estrutura do repositório

```text
oficina/
├── frontend/
│   └── Aplicação React
│
├── backend/
│   └── Aplicação Django
│
├── docs/
│   └── architecture.md
│
├── .gitignore
└── README.md
```

Cada aplicação terá seu próprio gerenciamento de dependências e suas próprias variáveis de ambiente.

A documentação técnica e as decisões de arquitetura ficam centralizadas em `docs/`.

## 4. Organização do sistema

O sistema será organizado em módulos de domínio.

Principais módulos:

- Dashboard
- Clientes
- Veículos
- Ordens de serviço
- Peças
- Pagamentos
- Financeiro

Cada módulo será responsável pelos dados e pelas regras relacionadas ao seu domínio.


## 5. Comunicação entre frontend e backend

O frontend consome a API REST disponibilizada pelo Django REST Framework.

A comunicação utiliza Axios, enquanto o TanStack Query gerencia os dados recebidos da API.

Essa separação mantém as responsabilidades organizadas e facilita a manutenção.

## 6. Variáveis de ambiente

Cada aplicação terá seu próprio arquivo `.env`.

## 7. Git e fluxo de desenvolvimento

O projeto utiliza três tipos de branches:

| Branch | Responsabilidade |
|---|---|
| `main` | Código estável e validado |
| `dev` | Integração das funcionalidades |
| `feature/*` | Desenvolvimento de funcionalidades |
| `fix/*` | Correção de problemas |

### Fluxo de trabalho

1. Criar uma branch `feature/*` ou `fix/*` a partir de `dev`.
2. Desenvolver e testar a alteração.
3. Fazer merge da branch de trabalho em `dev`.
4. Testar a integração das funcionalidades.
5. Quando validado, fazer merge de `dev` em `main`.

Não desenvolver diretamente nas branches `main` e `dev`.

### Padrão de commits

Utilizamos Conventional Commits:

| Prefixo | Utilização |
|---|---|
| `feat:` | Nova funcionalidade |
| `fix:` | Correção |
| `refactor:` | Refatoração |
| `test:` | Testes |
| `docs:` | Documentação |
| `chore:` | Configurações e manutenção |

## 8. Testes

Os testes serão desenvolvidos durante a implementação, não apenas ao final do projeto.

### Frontend
- Vitest
- React Testing Library

### Backend
- Django Test Framework
- DRF APIClient

Testes ponta a ponta (E2E) serão avaliados em uma etapa posterior.

## 9. Documentação técnica

As decisões e os padrões de arquitetura estão documentados em:

- `docs/architecture.md`: organização do frontend e backend, estrutura de módulos, padrões de código, responsabilidades e exemplos de implementação.

A documentação deverá acompanhar a evolução do projeto, sendo atualizada quando decisões importantes forem modificadas.

## 10. Ambiente e execução

Os comandos de instalação e execução serão documentados conforme a configuração de cada aplicação for implementada.

O frontend utilizará npm e o backend utilizará um ambiente virtual Python (`.venv`) com dependências registradas em `requirements.txt`.

O banco de dados será PostgreSQL, acessado exclusivamente pelo backend.

## 11. Evolução do projeto

O desenvolvimento será realizado em etapas, priorizando primeiro as funcionalidades essenciais do MVP.

A aplicação será executada localmente durante o desenvolvimento.

Antes de disponibilizar o sistema em produção, serão implementados os mecanismos de autenticação e controle de acesso, além da infraestrutura necessária para implantação e armazenamento de arquivos.

---

**Projeto:** Sistema de Gestão para Oficina Mecânica  
**Arquitetura:** Monólito modular  
**Repositório:** Monorepo  
**Status:** Em desenvolvimento
