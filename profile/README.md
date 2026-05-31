# CashLens

O **CashLens** é uma plataforma de gestão financeira para pequenos negócios. O sistema centraliza vendas e despesas, transforma os registros em indicadores de desempenho e oferece recursos para acompanhar a saúde financeira da operação.

## Visão Geral

O CashLens permite importar ou cadastrar movimentações financeiras, analisar resultados por período e visualizar indicadores como receita, despesas, custos, margem operacional e fluxo de caixa. A aplicação também conta com uma assistente de IA para apoiar consultas, diagnósticos, previsões e simulações com base nos dados cadastrados.

Entre as principais funcionalidades estão:

- dashboard financeiro com indicadores consolidados;
- DRE e análise waterfall do resultado;
- importação de vendas e despesas com preview antes da confirmação;
- cadastro e ajuste manual de movimentações;
- histórico de importações, tratamento de inconsistências e rollback;
- autenticação e controle de acesso;
- assistente de IA com consultas financeiras, embeddings semânticos e ferramentas especializadas.

## Tecnologias

### Frontend

- React
- Vite
- React Router
- Axios
- Zustand
- ECharts

### Backend

- Java 17
- Spring Boot
- Spring Security e OAuth2 Resource Server
- Spring Data JPA
- Flyway
- PostgreSQL com pgvector
- Keycloak
- LangChain4j e Gemini API

## Repositórios

| Repositório | Descrição |
| --- | --- |
| [cashlens-api](https://github.com/CashLens-Project/cashlens-api) | Backend Spring Boot, regras de negócio, persistência, segurança e integração com IA. |
| [CashLens-Front](https://github.com/CashLens-Project/CashLens-Front) | Interface web em React para uso das funcionalidades do sistema. |
| [CashLens-Docs](https://github.com/CashLens-Project/CashLens-Docs) | Documentação geral do projeto, incluindo visão, requisitos, arquitetura, casos de uso e protótipos. |
| [CashLens_Docs_Teste_Software](https://github.com/CashLens-Project/CashLens_Docs_Teste_Software) | Documentos utilizados na disciplina de Teste de Software. |
