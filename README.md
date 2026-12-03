# 🏫 EduConnect — API Back-End

![.NET](https://img.shields.io/badge/-.NET_10-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![C#](https://img.shields.io/badge/-C%23-239120?style=for-the-badge&logo=c-sharp&logoColor=white)
![Entity Framework Core](https://img.shields.io/badge/-Entity_Framework_Core-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![SQL Server](https://img.shields.io/badge/-SQL_Server-CC2927?style=for-the-badge&logo=microsoft-sql-server&logoColor=white)
[![Build .NET 10](https://github.com/DevPeress/EduConnect-API/actions/workflows/dotnet.yml/badge.svg)](https://github.com/DevPeress/EduConnect-API/actions/workflows/dotnet.yml)

## 📘 Descrição

A **EduConnect API** é o back-end do sistema de gestão escolar **EduConnect**, responsável pela camada de dados e pelas regras de negócio consumidas pelo front-end [EduConnect-Web](https://github.com/DevPeress/EduConnect-Web).

Desenvolvida em **C# com .NET 10**, a solução é organizada em **arquitetura em camadas, no padrão MVC**, separando apresentação (Controllers/Web API), aplicação, domínio, infraestrutura de dados e injeção de dependência — o que facilita manutenção, evolução e testes.

### Arquitetura em camadas (MVC)

```text
Apresentação (MVC / Controllers)  →  recebe as requisições e devolve as respostas
        ↓
Application                       →  regras de aplicação, DTOs/mapeamentos (AutoMapper) e autenticação JWT
        ↓
Domain                            →  entidades, enums e interfaces — o núcleo do negócio, sem dependência externa
        ↑
Infra.Data                        →  EF Core, Context, Migrations e Repositories (implementa as interfaces do Domain)
Infra.IoC                         →  registro e composição das dependências entre as camadas
CrossCutting                      →  entidades e utilitários compartilhados por todas as camadas
```

---

## ✨ Domínio e Funcionalidades

O modelo de domínio cobre as principais áreas de uma escola:

- **Pessoas e contas** — alunos, professores e funcionários (`Aluno`, `Professor`, `Funcionario`, `Pessoa`, `Conta`)
- **Turmas e disciplinas** — turmas, disciplinas e seus vínculos (`Turma`, `Disciplinas`, `TurmaDisciplina`, `ProfessorDisciplina`)
- **Notas e boletim** — notas por disciplina, boletim e atividades (`Notas`, `DisciplinaNota`, `Boletim`, `Atividades`)
- **Frequência** — controle de presença (`Presenca`)
- **Financeiro** — registros financeiros da escola (`Financeiro`)
- **Dashboard administrativo** — consultas agregadas via *stored procedures* e repositório dedicado (`DashBoardAdminRepository`)
- **Busca e filtros** — filtros dedicados por pessoa, turma, disciplina, financeiro e registro (`FiltroPessoa`, `FiltroTurma`, `FiltroDisciplinas`, `FiltroFinanceiro`, `FiltroRegistro`)
- **Autenticação** — suporte a autenticação **JWT Bearer** na camada de aplicação

---

## 🧰 Tecnologias Utilizadas

| Área | Tecnologia |
| --- | --- |
| Linguagem / Framework | C# · **.NET 10** |
| Banco de dados | **SQL Server** |
| ORM | **Entity Framework Core 10** (com Migrations) |
| Autenticação | **Microsoft.AspNetCore.Authentication.JwtBearer 10** |
| Mapeamento | **AutoMapper 16** |
| Tratamento de resultados | **FluentResults 4** |
| Relatórios / PDF | **QuestPDF** |
| Testes | **xUnit**, **FluentAssertions** e **Bogus** |
| CI | **GitHub Actions** — restore + build em Release a cada push/PR na `main` |

---

## 🗂 Estrutura do Projeto

```text
EduConnect-API/
├── WebApplication1/                        # Apresentação — projeto Web API (startup)
│   ├── Controllers/                        # Aluno, Atividades, Conta, DashBoardAdmin, Disciplinas,
│   │                                       # Financeiro, Funcionario, Notas, Professor, Registro, Turma
│   ├── MiddleWares/                        # JWT, CORS, Authorization, DI, ErrorHandling, Auditoria etc.
│   ├── ViewModels/                         # Modelos de resposta da API
│   ├── Program.cs                          # Inicialização da API
│   └── appsettings.json                    # Configurações (DB, JWT etc.)
├── EduConnect.Domain/                      # Domínio
│   ├── Entities/                           # Aluno, Turma, Notas, Presenca, Financeiro etc.
│   ├── Enums/
│   └── Interfaces/
├── EduConnect.Application/                 # Camada de aplicação
│   ├── DTO/                                # DTOs de cadastro, atualização e consulta
│   ├── Services/                           # AlunoService, NotasService, JWTService, AuditService etc.
│   └── Common/Auditing/                    # Contexto de auditoria
├── EduConnect.Infra.Data/                  # Infraestrutura de dados
│   ├── Context/                            # EduContext (EF Core) + stored procedures
│   ├── Migrations/                         # Migrations do EF Core
│   ├── ModelCreating/                      # Configuração do modelo
│   ├── Repositories/                       # Aluno, Turma, Notas, Professor, Financeiro, Dashboard etc.
│   ├── Helpers/
│   └── StoredProcedures/                   # Scripts SQL do dashboard administrativo
├── EduConnect.Infra.IoC/                   # Injection.cs (DI) e Mapper.cs (AutoMapper)
├── EduConnect.Infra.CrossCutting.Entities/ # Entidades transversais
├── EduConnect.Infra.CrossCutting.Utils/    # Utilitários e validações compartilhadas
├── EduConnect.Tests/                       # Testes automatizados (xUnit)
│   └── CrossCutting.Utils/                 # Ex.: ValidationHelpersTest
├── .github/workflows/dotnet.yml            # CI: build .NET 10
└── EduConnect.slnx                         # Solution
```

---

## ⚙️ Pré-requisitos

- [.NET 10 SDK](https://dotnet.microsoft.com/download)
- SQL Server (local ou em container)
- Ferramenta de linha de comando do EF Core (opcional, para migrations):

```bash
dotnet tool install --global dotnet-ef
```

---

## 🚀 Como Executar

```bash
# 1. Clone o repositório
git clone https://github.com/DevPeress/EduConnect-API
cd EduConnect-API

# 2. Restaure as dependências e compile a solução
dotnet restore
dotnet build --configuration Release

# 3. Execute a API a partir do projeto de apresentação (WebApplication1)
dotnet run --project WebApplication1
```

### Configuração do banco de dados

Configure a *connection string* do SQL Server e as chaves do JWT no `WebApplication1/appsettings.json` (ou via *user secrets*/variáveis de ambiente — nunca versione credenciais reais):

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Database=EduConnect;Trusted_Connection=True;TrustServerCertificate=True"
  },
  "Jwt": {
    "Key": "<chave-secreta-local>",
    "Issuer": "EduConnect",
    "Audience": "EduConnect"
  }
}
```

### Aplicando as migrations

As migrations ficam em `EduConnect.Infra.Data/Migrations`:

```bash
dotnet ef database update --project EduConnect.Infra.Data
```

---

## ✅ Testes

```bash
dotnet test EduConnect.Tests
```

Os testes utilizam **xUnit**, **FluentAssertions** para asserções e **Bogus** para geração de dados de teste.

---

## 🔗 Projeto Relacionado

- **Front-end:** [EduConnect-Web](https://github.com/DevPeress/EduConnect-Web) — React + TypeScript que consome esta API, com dashboards para administradores, professores, alunos e responsáveis.

---

## 👨‍💻 Autor

**Fabrício Peres** — Engenheiro de Software Trainee (Full-Stack) na TIVIT

[![GitHub](https://img.shields.io/badge/-GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/DevPeress)
[![LinkedIn](https://img.shields.io/badge/-LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/devperes)
