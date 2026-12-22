# BuscaCasa

![.NET 8](https://img.shields.io/badge/.NET-8.0-512BD4?logo=dotnet&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-database-4169E1?logo=postgresql&logoColor=white)
![EF Core](https://img.shields.io/badge/EF%20Core-8.0-512BD4)
![Docker](https://img.shields.io/badge/Docker-ready-2496ED?logo=docker&logoColor=white)
![Swagger](https://img.shields.io/badge/Swagger-OpenAPI-85EA2D?logo=swagger&logoColor=black)

API REST para divulgação de imóveis e agendamento de visitas. Modela o fluxo completo de um portal imobiliário: imobiliárias cadastram imóveis, proprietários cedem o uso, corretores acompanham visitas e usuários favoritam o que querem ver depois.

Construída em .NET 8 com separação em três camadas, PostgreSQL via Entity Framework Core, migrações versionadas, injeção de dependência por interface em toda a cadeia e documentação OpenAPI gerada a partir dos controllers.

## Sobre o projeto

O domínio é o de um portal imobiliário real, e isso aparece no modelo: um imóvel não tem endereço próprio — ele é oferecido por uma imobiliária (que tem endereço), pertence a um proprietário e é comercializado com um valor. Quem quer visitar agenda com um corretor e a visita tem status próprio. Quem só quer acompanhar favorita.

| Recurso | Papel no domínio |
|---|---|
| `Imovel` | O bem anunciado: nome, descrição, tipo de uso, tipo de construção e status |
| `Propriedade` | Liga imóvel + proprietário + imobiliária (o mesmo imóvel pode ser oferecido por mais de uma) |
| `TipoComercializacaoImovel` | Preço do imóvel por tipo de comercialização (venda, aluguel…) |
| `Visita` | Agendamento entre usuário, imóvel e corretor, com status |
| `Favorito` | Relação usuário ↔ imóvel |
| `Usuario`, `Corretor`, `Proprietario` | Atores do domínio: corretor e proprietário são perfis ligados 1:1 a um usuário |
| `Estado`, `Municipio`, `Regiao`, `Endereco` | Localização |
| `Status*`, `Tipo*` | Tabelas de apoio que normalizam os enums do domínio |

## Arquitetura

Três projetos, dependências apontando só para dentro: a API conhece Infra e Domain, Infra conhece Domain, e Domain não conhece ninguém.

```mermaid
flowchart LR
    subgraph API["BuscaCasa (API)"]
        C[Controllers]
        DI[ConfigureInjections]
    end
    subgraph DOM["Domain"]
        S[Services]
        I[Interfaces<br/>IRepositories / IServices]
        DTO[DTOs]
        E[Entities]
    end
    subgraph INF["Infra"]
        R[Repositories]
        DB[PostgresDbContext]
        M[Migrations]
    end
    PG[(PostgreSQL)]

    C --> S
    S --> I
    R -.implementa.-> I
    R --> DB
    DB --> PG
    DI -.registra.-> S
    DI -.registra.-> R
```

O fluxo de uma requisição é sempre o mesmo: o controller recebe, valida o essencial e delega ao service; o service aplica regra de negócio e chama a interface do repositório; o repositório consulta o `PostgresDbContext` e devolve DTO — a entidade não sai do Infra.

### Modelo de dados

```mermaid
erDiagram
    USUARIO ||--o{ FAVORITO : favorita
    USUARIO ||--o{ VISITA : agenda
    USUARIO ||--o| CORRETOR : "é"
    USUARIO ||--o| PROPRIETARIO : "é"
    IMOVEL ||--o{ FAVORITO : recebe
    IMOVEL ||--o{ VISITA : recebe
    IMOVEL ||--o{ PROPRIEDADE : tem
    IMOVEL ||--o{ TIPO_COMERCIALIZACAO_IMOVEL : precifica
    PROPRIETARIO ||--o{ PROPRIEDADE : cede
    IMOBILIARIA ||--o{ PROPRIEDADE : anuncia
    IMOBILIARIA ||--o{ CORRETOR : emprega
    IMOBILIARIA }o--|| ENDERECO : fica_em
    ENDERECO }o--|| MUNICIPIO : pertence_a
    MUNICIPIO }o--|| ESTADO : pertence_a
    CORRETOR ||--o{ VISITA : acompanha
    IMOVEL }o--|| STATUS_IMOVEL : tem
    IMOVEL }o--|| TIPO_USO_IMOVEL : tem
    IMOVEL }o--|| TIPO_CONSTRUCAO_IMOVEL : tem
    VISITA }o--|| STATUS_VISITA : tem
```

São 20 `DbSet`s mapeados com `IEntityTypeConfiguration` por entidade (`Infra/DbConfigurations`), o que mantém o `OnModelCreating` como uma lista de registro e cada mapeamento isolado no seu arquivo. O histórico tem quatro migrações versionadas, de `InitialCreate` até `ConstrucaoBanco`.

## Como rodar

Pré-requisitos: .NET SDK 8.0, PostgreSQL acessível e a CLI do EF Core (`dotnet tool install --global dotnet-ef`).

```bash
git clone https://github.com/SteveSilvas/BuscaCasa.git
cd BuscaCasa

# 1. connection string fora do código
cd BuscaCasa
dotnet user-secrets init
dotnet user-secrets set "ConnectionStrings:DefaultConnection" \
  "Host=localhost;Port=5432;Username=postgres;Password=SUA_SENHA;Database=busca_casa;"

# 2. banco
dotnet ef database update --project ../Infra --startup-project .

# 3. API + Swagger
dotnet run
```

A API sobe em `http://localhost:5088` e o Swagger UI em `http://localhost:5088/swagger` — ele só é habilitado em `Development`, de propósito.

### Com Docker

```bash
docker build -f BuscaCasa/Dockerfile -t buscacasa .
docker run -p 8080:8080 \
  -e ASPNETCORE_ENVIRONMENT=Development \
  -e ConnectionStrings__DefaultConnection="Host=host.docker.internal;Port=5432;Username=postgres;Password=SUA_SENHA;Database=busca_casa;" \
  buscacasa
```

O `Dockerfile` é multi-stage (`sdk` para build, `aspnet` para runtime), roda como usuário `app` e publica em `8080`/`8081`.

### Configuração por ambiente

`ConfigureInjections` escolhe a connection string pelo ambiente: `DefaultConnection` em `Development`, `ProductionConnection` nos demais. Como `AddEnvironmentVariables()` é a última fonte registrada, variáveis de ambiente sobrescrevem qualquer `appsettings`.

O repositório **não versiona credencial de ambiente real**. As únicas que aparecem no código são o padrão local (`localhost`, senha `root`), que serve só para desenvolvimento. Em produção, a connection string vem de fora:

```bash
# Docker
docker run -p 8080:8080 \
  -e ASPNETCORE_ENVIRONMENT=Production \
  -e ConnectionStrings__ProductionConnection="Host=SEU_HOST;Port=5432;Database=busca_casa;Username=SEU_USER;Password=SUA_SENHA;" \
  buscacasa
```

```bash
# systemd / VPS: /etc/buscacasa.env
ASPNETCORE_ENVIRONMENT=Production
ConnectionStrings__ProductionConnection=Host=SEU_HOST;Port=5432;Database=busca_casa;Username=SEU_USER;Password=SUA_SENHA;
```

Se `ProductionConnection` não estiver definida, a API **falha na subida** com `InvalidOperationException: String de connexão não encontrada.` — falhar cedo é melhor que subir apontando para o banco errado.

`appsettings.Production.json` está no `.gitignore`: se precisar de um arquivo local de produção, ele fica fora do controle de versão. Para desenvolvimento, use `dotnet user-secrets`.

## Endpoints

Todas as rotas são geradas por `[Route("[controller]")]`, sem prefixo `/api`.

| Recurso | Rotas |
|---|---|
| Usuário | `GET /User/{userId}` · `POST /User/Signup` · `POST /User/Signin` |
| Município | `GET /Municipio` · `GET /Municipio/{idEstado}` |
| Imóvel | `GET /Imovel` |
| Endereço | `GET /Endereco` |
| Imobiliária | `GET /Imobiliaria` |
| Corretor | `GET /Corretor` |
| Proprietário | `GET /Proprietario` |
| Propriedade | `GET /Propriedade` |
| Visita | `GET /Visita` |
| Favorito | `GET /Favorito` |
| Estado / Região | `GET /Estado` · `GET /Regiao` |
| Status de imóvel, usuário e visita | `GET /StatusImovel` · `GET /StatusUsuario` · `GET /StatusVisita` |
| Tipo de comercialização | `GET /TipoComercializacao` · `GET /TipoComercializacaoImovel` |
| Tipo de construção / uso | `GET /TipoConstrucaoImovel` · `GET /TipoUsoImovel` |
| Tipo de usuário | mapeado no domínio, controller ainda sem endpoints |

O `Signup` já aplica as regras de senha (mínimo 8 caracteres e composição forte) e valida o e-mail antes de persistir.

## Estado atual

Projeto em desenvolvimento, e o README diz isso em vez de fingir conclusão:

- [x] Modelagem de domínio completa (20 entidades) e migrações
- [x] Camadas, DTOs, injeção de dependência por interface
- [x] Consultas de leitura para os recursos principais
- [x] Cadastro de usuário com validação de e-mail e força de senha
- [ ] CRUD de escrita (POST/PUT/DELETE) nos recursos
- [ ] Autenticação JWT — o `Signin` hoje valida o usuário e devolve um placeholder, o token real é o próximo passo
- [ ] Testes automatizados
- [ ] Paginação e filtros nas listagens

## Estrutura

```
BuscaCasa/
├── BuscaCasa/            # API: controllers, DI, Swagger, Dockerfile
│   ├── Controllers/      # 20 controllers
│   ├── Settings/Injections/ConfigureInjections.cs
│   └── Dockerfile
├── Domain/               # regras e contratos, sem dependência externa
│   ├── Entities/         # 20 entidades
│   ├── DTOs/
│   ├── Interfaces/       # IRepositories e IServices
│   ├── Services/
│   └── Helpers/          # EmailHandler, PasswordHandler
├── Infra/                # EF Core + PostgreSQL
│   ├── Context/PostgresDbContext.cs
│   ├── DbConfigurations/ # um IEntityTypeConfiguration por entidade
│   ├── Repositories/
│   └── Migrations/
└── Docs/                 # arquitetura, modelagem e diagramas
```
