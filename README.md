# PersonCRUD

Uma API RESTful para gerenciamento de pessoas com operações CRUD completas. Desenvolvida com ASP.NET Core 8.0 e Entity Framework Core.

## 📋 Sobre o Projeto

PersonCRUD é uma aplicação web que fornece endpoints para criar, ler, atualizar e deletar registros de pessoas. A aplicação utiliza o padrão REST e armazena os dados em um banco de dados SQLite, oferecendo uma solução leve e autocontida para gerenciamento de dados pessoais.

## 🚀 Tecnologias Utilizadas

### Backend
- **ASP.NET Core 8.0** - Framework web moderno e de alto desempenho
- **Entity Framework Core 8.0.10** - ORM para acesso aos dados
- **SQLite** - Banco de dados leve e embarcado
- **Swagger/OpenAPI 6.6.2** - Documentação interativa das APIs

### Ferramentas
- **.NET 8.0** - Runtime
- **C# 12** - Linguagem de programação

## 📁 Estrutura do Projeto

```
├── Program.cs                 # Configuração principal da aplicação
├── PersonCRUD.csproj          # Arquivo de projeto .NET
├── PersonCRUD.http            # Arquivo de testes HTTP
├── appsettings.json           # Configurações da aplicação
├── Models/
│   ├── PersonModel.cs         # Modelo de domínio para Pessoa
│   └── PersonRequest.cs       # DTO para requisições
├── Data/
│   └── PersonContext.cs       # DbContext do Entity Framework
├── Routes/
│   └── PersonRoute.cs         # Definição de rotas e endpoints
└── Migrations/                # Migrações do Entity Framework Core
```

## 🔧 Funcionalidades

### Endpoints da API

#### 1. **Criar Pessoa**
```http
POST /person
Content-Type: application/json

{
  "name": "João Silva"
}
```

#### 2. **Listar Todas as Pessoas**
```http
GET /person
```

#### 3. **Atualizar Pessoa**
```http
PUT /person/{id}
Content-Type: application/json

{
  "name": "João da Silva"
}
```

#### 4. **Desativar Pessoa**
```http
DELETE /person/{id}
```

## 💾 Modelo de Dados

### PersonModel
- **Id** (Guid): Identificador único, gerado automaticamente
- **Name** (string): Nome da pessoa

#### Operações do Modelo
- `ChangeName(string name)`: Altera o nome da pessoa
- `SetInative()`: Marca a pessoa como desativada

### Instalação e Execução

1. Clone ou extraia o projeto:
```bash
cd PersonCRUD
```

2. Restaure as dependências:
```bash
dotnet restore
```

3. Execute o projeto:
```bash
dotnet run
```

4. A aplicação estará disponível em:
   - API: `https://localhost:5001`
   - Swagger UI: `https://localhost:5001/swagger/index.html`

## 📚 Documentação da API

A documentação interativa está disponível via Swagger UI. Após iniciar a aplicação, acesse:

```
https://localhost:5001/swagger/index.html
```

Ali você poderá visualizar todos os endpoints disponíveis, seus parâmetros e testar as requisições diretamente.

## 🗄 Banco de Dados

O projeto utiliza SQLite para armazenamento de dados. O arquivo do banco é criado automaticamente ao executar a aplicação.

### Migrações
As migrações do Entity Framework Core estão na pasta `Migrations/` e são aplicadas automaticamente ao iniciar a aplicação.
