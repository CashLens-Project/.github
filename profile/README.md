# CashLens

O CashLens é um sistema web de gestão financeira para empresas de diferentes portes, com recursos para organizar as contas do dia a dia e acompanhar o resultado do negócio.

## Visão geral

- Registrar vendas e despesas, acompanhar o vencimento das contas a pagar e a receber e consultar no extrato o que entrou e saiu do caixa.
- Importar planilhas CSV e XLSX. O usuário associa as colunas aos campos do sistema e revisa os lançamentos antes de confirmar a importação.
- Acompanhar receitas, custos, despesas e margem, comparar o resultado entre meses e exportar relatórios.
- Usar o CashLens AI para analisar os lançamentos, fazer previsões com base no histórico e simular cenários antes de tomar decisões financeiras.

## Tecnologias

| Área | Tecnologias |
| --- | --- |
| Interface web | React |
| API | Java 17 e Spring Boot |
| Dados e migrações | PostgreSQL e Flyway |
| Autenticação | Keycloak |
| Integrações | Gemini para IA, Asaas para cobranças e Resend para e-mails |
| Implantação | Docker e Nginx |
