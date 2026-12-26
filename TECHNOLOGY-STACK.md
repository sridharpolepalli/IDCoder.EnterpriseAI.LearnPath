# Technology stack

| Concern | .NET | Python |
| --- | --- | --- |
| Language | C# 14 on .NET 10 | Python 3.10+ |
| Web | ASP.NET Core | FastAPI |
| Data | EF Core, SQL Server, PostgreSQL | SQLAlchemy |
| AI abstractions | Microsoft.Extensions.AI | Official provider SDKs |
| Agents | Microsoft Agent Framework | Agent Framework Python where applicable |
| Tests | xUnit | pytest |
| Config | appsettings / Options / `.env` | pydantic-settings / `.env` |
| UI later | React + TypeScript | same frontend |

AI providers from Module 05:

- OpenAI Chat Completions, default model `gpt-6-luna`
- Groq OpenAI-compatible endpoint `https://api.groq.com/openai/v1`, default model `openai/gpt-oss-20b`
