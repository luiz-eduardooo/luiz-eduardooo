# Olá, eu sou o Luiz Eduardo 👋

**Desenvolvedor back-end Java** · Spring Boot · PostgreSQL · Docker

Estudante de Análise e Desenvolvimento de Sistemas (FAMINAS Muriaé, conclusão em 2027) · Muriaé, MG

Sou o único desenvolvedor de um escritório de contabilidade com cerca de 150 empresas clientes. Lá construí e mantenho **dois sistemas em produção**: um portal web usado pela equipe e pelos clientes, e uma plataforma SaaS multiempresa com emissão de NFS-e. Trabalho de ponta a ponta: levantamento com os usuários, modelagem do banco, testes automatizados, deploy em VPS e monitoramento.

🔎 **Em busca de estágio ou vaga júnior em back-end Java.**

---

## 🏢 O que estou construindo

> Os dois repositórios são privados da empresa. Por isso descrevo aqui a arquitetura e as decisões técnicas, sem código nem dados de clientes.

### Portal do escritório — Java 21 · Spring Boot · React + TypeScript · PostgreSQL

- Centraliza extratos bancários, fechamento de mês, caixa, boletos com mesa de aprovação, documentos e honorários, com permissões por módulo.
- Gestão de tarefas por setor com prazos, repetição mensal, notificações push (PWA) e relatório de desempenho.
- Integração com o **Integra Contador (Serpro)** via mTLS e certificado digital A1 para emitir guias e conferir pagamentos.
- **Servidor OAuth 2.0 + conector MCP** para a equipe consultar e gerenciar tarefas pelo Claude, com as mesmas permissões do portal.
- 10 serviços Python em containers que automatizam rotinas fiscais. Por exemplo, a apuração de tributos e a conversão de extratos PDF → OFX caíram de ~2 dias para ~20 minutos.
- Infra: migração de um PC local para VPS com Docker Compose, HTTPS com Caddy, backup fora da VPS e monitoramento (Uptime Kuma, GlitchTip).
- **+900 testes** no backend (JUnit, Mockito, repositório contra PostgreSQL) e **+350** nos serviços Python (pytest).

### Nexo — SaaS multiempresa · Java 21 · Spring Boot · React + TypeScript · PostgreSQL

- Monólito modular (conta, fiscal, aluguéis, estoque, financeiro) com **um schema PostgreSQL por módulo** e migrations com Flyway.
- Isolamento entre clientes com **Row Level Security** do PostgreSQL: a conta da sessão é aplicada em cada transação e a aplicação usa um usuário de banco que não é dono das tabelas.
- Sessão em cookie httpOnly (Spring Session JDBC) com CSRF, senhas com Argon2, bloqueio por tentativas e auditoria imutável.
- Emissão de **NFS-e no padrão nacional**: assinatura XMLDSig com certificado A1 cifrado (AES-256-GCM), validação por XSD e proteção contra emissão duplicada.
- Estoque a partir do XML da NF-e, com custo médio ponderado e contas a pagar na mesma transação.
- **+1.100 testes**, com integração em PostgreSQL real via **Testcontainers** para o RLS e o módulo fiscal.

### Como eu trabalho

Fluxo issue → pull request, CI no GitHub Actions e revisão automática de código. Uso IA de forma estruturada: eu defino a arquitetura e reviso cada mudança; agentes (Claude) implementam em branches isoladas com `git worktree`, em PRs pequenos e com testes obrigatórios.

---

## 🛠️ Stack

- **Linguagens:** Java · Python · TypeScript · JavaScript · SQL
- **Back-end:** Spring Boot · Spring Security · Spring Session · OAuth 2.0 · JPA/Hibernate · Flyway · REST · Node.js · FastAPI
- **Banco:** PostgreSQL (RLS, schemas, constraints)
- **Testes:** JUnit · Mockito · Testcontainers · pytest
- **Front-end:** React · TypeScript · PWA
- **Infra:** Docker · Docker Compose · Linux (VPS) · Caddy · Nginx · GitHub Actions

---

## 📫 Contato

[LinkedIn](https://www.linkedin.com/in/luiz-eduardox) · luizeduardodeveloper@gmail.com
