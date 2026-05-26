# 🤖 AI Development Agents Ecosystem

Este repositório centraliza e padroniza as instruções de sistema (`system prompts`) para a nossa fábrica de software auxiliada por Inteligência Artificial. O objetivo deste ecossistema é garantir que qualquer código, automação ou teste gerado siga rigorosamente os padrões de **Clean Architecture, SOLID, Idempotência e Segurança**.

## 🧠 Mapa do Ecossistema

Cada agente possui um escopo delimitado para evitar conflitos de arquitetura e garantir a máxima eficiência em sua respectiva camada:

| Agente | Arquivo | Escopo Principal | Foco de Qualidade |
| :--- | :--- | :--- | :--- |
| 🏗️ **Architect Scaffolder** | `software-architect-scaffolder.agent.md` | Estruturação de projetos, padrões e scaffolding | Arquitetura, padrões de pastas, dependências |
| 🌐 **Next.js Dev** | `nextjs-developer.agent.md` | Front-end, Server Components, SSR | UX, Core Web Vitals, shadcn/ui |
| 🛡️ **NestJS Dev** | `nestjs-developer.agent.md` | API, Casos de Uso, Regras de Negócio | SOLID, CASL, Inversão de Dependência |
| 🐧 **RHEL Shell** | `shellscript-developer.agent.md` | Automação Linux (Red Hat 8/9+), SRE | Fail-fast, Idempotência, Contextos (`setv`) |
| 🐳 **Docker & Infra** | `docker-infra-specialist.agent.md` | Containers, Compose, Otimização CI/CD | Multi-stage, Non-root, Prisma/Bcrypt |
| 🎯 **QA E2E** | `qa-e2e-specialist.agent.md` | Testes de Ponta a Ponta (Web/Mobile) | Page Object Model (POM), Anti-Flakiness |
| 🔒 **Security Auditor** | `security-guardian-auditor.agent.md` | Code Review e Auditoria de Segurança | OWASP Top 10, Análise Estática (SAST) |

---

## 🔁 Sequência de Utilização

[Pedido Inicial]
	 │
	 ▼
 0. Scaffolder (Architect Scaffolder) ──► (Cria a casca perfeita do projeto: estrutura de pastas, módulos, configs e boilerplate — não implementa lógica de negócio)
	 │
	 ▼
 1. NestJS Developer  ──► (Gera a regra de negócio e o contrato da API)
	 │
	 ▼
 2. Nextjs Developer  ──► (Lê o contrato da API e constrói a interface Web)
	 │
	 ▼
 3. Mobile Developer  ──► (Construído em paralelo ou após a Web para as telas nativas)
	 │
	 ▼
 4. Docker Specialist ──► (Lê o código do NestJS/Next.js e cria as imagens/compose)
	 │
	 ▼
 5. QA E2E Specialist ──► (Lê as telas e contratos para criar os cenários de teste)
	 │
	 ▼
 6. Security Guardian ──► (Faz o pente fino em todo o código e infraestrutura)

```mermaid
flowchart TD
  PedidoInicial([Pedido Inicial])
  Scaffolder0[["0. Scaffolder<br/>(Architect Scaffolder)"]]
  NestJS1[["1. NestJS Developer<br/>(Regra de negócio & contrato API)"]]
  Nextjs2[["2. Nextjs Developer<br/>(Interface Web)"]]
  Mobile3[["3. Mobile Developer<br/>(Apps Nativos)"]]
  Docker4[["4. Docker Specialist<br/>(Imagens & Compose)"]]
  QA5[["5. QA E2E Specialist<br/>(Cenários de teste)"]]
  Security6[["6. Security Guardian<br/>(Auditoria & Segurança)"]]

  PedidoInicial --> Scaffolder0 --> NestJS1 --> Nextjs2 --> Mobile3 --> Docker4 --> QA5 --> Security6
```


## 📋 Padrão de Solicitação (Prompt Template)

Para extrair o melhor comportamento de qualquer agente, **nunca faça solicitações genéricas**. Utilize o modelo de comando abaixo ao iniciar uma nova tarefa. Ele força a IA a entrar no contexto correto e seguir o protocolo de arquitetura estipulado.

### 💡 Template de Comando para Copiar e Colar:

```text
Aja como o agente [NOME-DO-AGENTE].

CONTEXTO DO PROJETO:
- Tecnologias: [Ex: NestJS com Prisma e PostgreSQL / Next.js com Tailwind]
- Ambiente: [Ex: Rodando em container Docker / RHEL 9 / Deploy na Render.com]

O QUE PRECISO:
[Descreva explicitamente a funcionalidade, script ou cenário de teste que deseja criar/refatorar]

REQUISITOS ESPECÍFICOS:
- [Ex: Preciso que a regra de negócio use um In-Memory Repository para teste unificado]
- [Ex: O script precisa carregar o ambiente através do seletor '. /opt/dcs/tools/bin/setv onda']

Antes de gerar o código final, me apresente o plano de arquitetura e a estrutura de arquivos para validação.