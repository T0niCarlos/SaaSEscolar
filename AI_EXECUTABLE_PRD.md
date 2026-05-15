# AI-Executable PRD — SaaS de Gestão Escolar

**Versão:** 3.0  
**Data:** 15/05/2026  
**Status:** Ready for AI Implementation  
**Target Platform:** Antigravity

---

# 1. Product Overview

## Nome do Produto
Sistema SaaS de Gestão Escolar

## Objetivo do Produto
Construir um sistema de gestão escolar focado em:
- lançamento de notas
- visualização de boletim
- acompanhamento escolar pelos pais
- gestão administrativa básica
- rastreabilidade completa das alterações

O MVP deve substituir:
- planilhas manuais
- processos administrativos descentralizados
- comunicação informal entre escola e responsáveis

---

# 2. MVP Scope

## P0 — Obrigatório para MVP

### Autenticação
- Login
- Logout
- Refresh token
- Forgot password
- Reset password
- JWT Authentication
- HttpOnly Cookies
- RBAC

### Administração
- CRUD usuários
- CRUD turmas
- Associação professor ↔ turma
- Associação aluno ↔ responsável

### Professor
- Visualizar turmas
- Visualizar alunos
- Lançar notas
- Editar notas
- Registrar faltas

### Pais
- Visualizar filhos
- Visualizar boletim
- Visualizar agenda

### Sistema
- Auditoria completa
- Logs de alterações
- Controle de permissões
- Proteção de rotas

---

## P1 — Pós-MVP imediato
- Dashboard avançado
- Relatórios
- Agenda completa
- Filtros avançados

---

## P2 — Futuro
- Notificações
- Exportação PDF
- Exportação Excel
- WhatsApp
- IA
- Analytics

---

# 3. Business Rules

## Usuários

### Admin
Pode:
- criar usuários
- editar usuários
- excluir usuários
- criar turmas
- associar professores
- acessar auditoria
- acessar todos os dados

### Professor
Pode:
- visualizar apenas suas turmas
- lançar notas apenas de suas turmas
- editar notas apenas de suas turmas
- visualizar alunos de suas turmas

Não pode:
- acessar turmas de outros professores
- acessar auditoria global
- editar usuários

### Pai
Pode:
- visualizar apenas seus filhos
- visualizar notas
- visualizar agenda

Não pode:
- editar qualquer informação
- visualizar alunos de outros responsáveis

---

# 4. Core User Flows

## Fluxo Admin
1. Login
2. Dashboard
3. Criar turma
4. Criar professor
5. Associar professor à turma
6. Criar aluno
7. Associar responsável

---

## Fluxo Professor
1. Login
2. Dashboard
3. Selecionar turma
4. Selecionar disciplina
5. Editar notas
6. Salvar notas
7. Sistema registra auditoria

---

## Fluxo Pai
1. Login
2. Dashboard
3. Selecionar filho
4. Visualizar boletim
5. Visualizar agenda

---

# 5. Technology Stack

## Frontend
- Next.js 14+
- React
- TypeScript
- Tailwind CSS
- Shadcn/UI
- Zustand
- React Query

## Backend
- Node.js
- Express
- TypeScript
- Prisma ORM
- PostgreSQL

## Infra
- Vercel (frontend)
- Railway ou Render (backend)

---

# 6. Mandatory Technical Rules

## Regras Obrigatórias

- Não alterar stack
- Não adicionar microserviços
- Não utilizar Firebase
- Não utilizar MongoDB
- Não utilizar Supabase
- Não utilizar serverless architecture
- Não adicionar websocket no MVP
- Não adicionar features fora do escopo
- Não alterar nomenclatura definida
- Não criar endpoints não especificados
- Não duplicar lógica de negócio
- Não acessar Prisma diretamente nos Controllers

---

# 7. Backend Architecture

## Arquitetura Obrigatória

Estrutura:

Controller → Service → Repository → Prisma

Nunca:
- acessar banco no controller
- colocar lógica de negócio em rotas
- duplicar validações

---

## Backend Folder Structure

```txt
backend/
 ├── src/
 │   ├── controllers/
 │   ├── services/
 │   ├── repositories/
 │   ├── routes/
 │   ├── middleware/
 │   ├── validators/
 │   ├── utils/
 │   ├── types/
 │   ├── config/
 │   └── prisma/
```

---

## Validation Rules

- Toda entrada deve ser validada
- Utilizar Zod
- Nunca confiar em input do cliente
- Sanitizar dados
- Validar permissões antes de qualquer operação

---

# 8. Frontend Architecture

## Regras Obrigatórias

- Server Components por padrão
- Client Components apenas quando necessário
- Zustand apenas para auth/global state
- React Query para data fetching
- Componentes reutilizáveis
- Mobile-first
- TypeScript obrigatório

---

## Frontend Folder Structure

```txt
frontend/
 ├── src/
 │   ├── app/
 │   ├── components/
 │   ├── services/
 │   ├── hooks/
 │   ├── store/
 │   ├── types/
 │   ├── lib/
 │   ├── validators/
 │   └── styles/
```

---

# 9. Database Specification

## ORM
Prisma ORM

## Banco
PostgreSQL

---

## Entidades Obrigatórias

### User
Campos:
- id
- name
- email
- password_hash
- role
- created_at
- updated_at

---

### Student
Campos:
- id
- name
- registration_number
- parent_id
- created_at
- updated_at

---

### Class
Campos:
- id
- name
- year
- created_at
- updated_at

---

### Enrollment
Campos:
- id
- student_id
- class_id
- enrolled_date
- status

---

### ProfessorClass
Campos:
- id
- professor_id
- class_id
- subject

---

### Grade
Campos:
- id
- enrollment_id
- subject
- grade_1
- grade_2
- absences
- average
- status
- last_updated_by

---

### AgendaEvent
Campos:
- id
- title
- description
- event_date
- class_id
- event_type

---

### AuditLog
Campos:
- id
- user_id
- action
- entity_type
- entity_id
- old_values
- new_values
- ip_address
- user_agent
- created_at

---

# 10. Security Rules

## Autenticação

Obrigatório:
- JWT
- Refresh token
- HttpOnly cookies
- Token expiration
- Password hashing
- RBAC

---

## Password Rules

- Hash obrigatório
- Nunca salvar senha plaintext
- Reset token temporário
- Expiração do token de reset

---

## Permission Rules

### Professor
Só pode acessar:
- próprias turmas
- próprios alunos
- próprias notas

### Pai
Só pode acessar:
- próprios filhos
- notas dos filhos
- agenda dos filhos

---

# 11. API Specification

## Auth Routes

```txt
POST   /api/auth/login
POST   /api/auth/logout
POST   /api/auth/refresh-token
POST   /api/auth/forgot-password
POST   /api/auth/reset-password
```

---

## Admin Routes

```txt
GET    /api/admin/users
POST   /api/admin/users
PUT    /api/admin/users/:id
DELETE /api/admin/users/:id

GET    /api/admin/classes
POST   /api/admin/classes
PUT    /api/admin/classes/:id

POST   /api/admin/classes/:classId/assign-professor

GET    /api/admin/audit-logs
```

---

## Professor Routes

```txt
GET    /api/professor/classes
GET    /api/professor/classes/:classId/students
GET    /api/professor/grades/:classId
PUT    /api/professor/grades
DELETE /api/professor/grades/:gradeId
```

---

## Parent Routes

```txt
GET /api/parent/students
GET /api/parent/student/:studentId/grades
GET /api/parent/student/:studentId/agenda
GET /api/parent/student/:studentId/summary
```

---

# 12. UI Requirements

## Design

Estilo:
- clean
- moderno
- minimalista
- corporativo
- responsivo

---

## Obrigatório

- Loading states
- Error handling
- Toast notifications
- Skeleton loading
- Responsividade
- Dark mode ready

---

# 13. Audit System

## Regras

Toda alteração deve gerar AuditLog.

Eventos obrigatórios:
- login
- logout
- criação de usuário
- edição de usuário
- criação de turma
- atualização de nota
- exclusão de nota

---

# 14. Non-Functional Requirements

## Performance

- APIs abaixo de 300ms
- Queries otimizadas
- Índices obrigatórios
- Paginação obrigatória

---

## Qualidade

- ESLint
- Prettier
- Strict TypeScript
- Clean code
- Reusable components

---

## Escalabilidade

Sistema deve suportar:
- múltiplas escolas
- múltiplos professores
- múltiplos responsáveis
- crescimento horizontal futuro

---

# 15. Testing Requirements

## Backend

Obrigatório:
- unit tests
- auth tests
- RBAC tests
- permission tests
- integration tests

---

## Frontend

Obrigatório:
- component tests
- route protection tests
- auth flow tests

---

# 16. Deployment

## Frontend
Deploy obrigatório:
- Vercel

## Backend
Deploy obrigatório:
- Railway ou Render

## Banco
- PostgreSQL
- migrations Prisma
- environment variables

---

# 17. Implementation Order

## Etapa 1 — Setup Base

Implementar:
- monorepo
- TypeScript
- ESLint
- Prettier
- Prisma
- PostgreSQL
- estrutura backend
- estrutura frontend

Não implementar features ainda.

---

## Etapa 2 — Banco de Dados

Implementar:
- schema Prisma
- migrations
- índices
- relacionamentos
- seeds

---

## Etapa 3 — Auth

Implementar:
- login
- logout
- JWT
- refresh token
- RBAC
- middleware auth

---

## Etapa 4 — Admin

Implementar:
- CRUD usuários
- CRUD turmas
- associação professor/turma
- associação responsável/aluno

---

## Etapa 5 — Professor

Implementar:
- visualização turmas
- visualização alunos
- edição notas
- cálculo médias
- auditoria

---

## Etapa 6 — Pais

Implementar:
- visualização filhos
- boletim
- agenda
- resumo acadêmico

---

## Etapa 7 — Frontend Final

Implementar:
- layouts
- sidebars
- tabelas
- formulários
- estados loading
- tratamento erros

---

## Etapa 8 — Testes

Implementar:
- testes auth
- testes RBAC
- testes integração
- testes frontend

---

## Etapa 9 — Deploy

Implementar:
- deploy frontend
- deploy backend
- variáveis ambiente
- banco produção

---

# 18. AI Execution Rules

## Regras Obrigatórias para IA

- Nunca assumir requisitos ausentes
- Nunca inventar features
- Nunca alterar stack
- Nunca alterar estrutura de pastas
- Nunca gerar código fora do escopo atual
- Sempre seguir Implementation Order
- Sempre reutilizar componentes existentes
- Sempre validar TypeScript
- Sempre modularizar código
- Sempre aplicar RBAC
- Sempre validar permissões
- Sempre registrar auditoria

---

# 19. Anti-Hallucination Constraints

## Proibido

- Firebase
- MongoDB
- Supabase
- Microservices
- Websocket
- GraphQL
- Zustand para server state
- Código inline gigante
- Business logic no frontend
- Prisma em Controllers

---

# 20. Final Objective

Ao final do MVP o sistema deve permitir:

1. Admin criar usuários e turmas
2. Professor lançar notas
3. Pais visualizarem boletim
4. Sistema registrar auditoria completa
5. Sistema operar com RBAC seguro
6. Frontend responsivo e funcional
7. Backend modular e escalável

---

# 21. Expected Deliverables

## Backend
- API REST completa
- Prisma schema
- Middlewares
- Controllers
- Services
- Repositories
- Validators
- Tests

---

## Frontend
- Next.js app
- Protected routes
- Login
- Dashboards
- Grades table
- Responsive UI
- Error states

---

## Infra
- Deploy funcional
- Environment variables
- Banco conectado
- Build funcionando

---

# 22. Final Status

Status esperado:

🟢 Production-Ready MVP

O sistema deve estar:
- funcional
- seguro
- modular
- escalável
- auditável
- pronto para expansão futura

