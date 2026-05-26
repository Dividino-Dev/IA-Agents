# 🤖 AI Development Agents Ecosystem

Este repositório centraliza e padroniza as instruções de sistema (`system prompts`) para a nossa fábrica de software auxiliada por Inteligência Artificial. O objetivo deste ecossistema é garantir que qualquer código, automação ou teste gerado siga rigorosamente os padrões de **Clean Architecture, SOLID, Idempotência e Segurança**.

## 🧠 Mapa do Ecossistema

Cada agente possui um escopo delimitado para evitar conflitos de arquitetura e garantir a máxima eficiência em sua respectiva camada:

| Agente | Arquivo | Escopo Principal | Foco de Qualidade |
| :--- | :--- | :--- | :--- |
| 🏗️ **Software Architect** | `software-architect-scaffolder.agent.md` | Estruturação de projetos, dependências e scaffolding | Arquitetura, padrões de pastas, tsconfig, package.json |
| 🛡️ **NestJS Developer** | `nestjs-developer.agent.md` | Backend dentro de /api, Casos de Uso e Regras de Negócio | SOLID, CASL, Inversão de Dependência, Contratos API |
| 🌐 **Nextjs Developer** | `nextjs-developer.agent.md` | Front-end, Server Components, consome contrato NestJS | UX, Core Web Vitals, shadcn/ui, Interface Web |
|  **Docker Specialist** | `docker-infra-specialist.agent.md` | Containers, Multi-stage, Otimização para Prisma/Bcrypt | Multi-stage, Non-root, CI/CD, Imagens Otimizadas |
| 📊 **SRE & Observability** | `sre-observability-specialist.agent.md` | OpenTelemetry, métricas, logs JSON e painéis Grafana | Telemetria Distribuída, Monitoramento, Alertas |
| 🎯 **QA E2E Specialist** | `qa-e2e-specialist.agent.md` | Testes Page Objects varrendo UI e rotas | Page Object Model (POM), Anti-Flakiness, Cenários E2E |
| 🔒 **Security Guardian** | `security-guardian-auditor.agent.md` | Validação da esteira contra brechas antes de commit/deploy | OWASP Top 10, SAST, Code Review de Segurança |

---

## 🔁 Sequência de Utilização

```
[Pedido Inicial]
              │
              ▼
 0. Software Architect   ──► (Cria a árvore de pastas, tsconfig, package.json com dependências)
              │
              ▼
 1. NestJS Developer     ──► (Preenche o backend dentro de /api baseado nas pastas e contratos)
              │
              ▼
 2. Nextjs Developer     ──► (Consome o contrato do NestJS e constrói a interface Web)
              │
              ▼
 3. Docker Specialist    ──► (Lê o código e empacota tudo em Multi-stage com Prisma/Bcrypt imunes)
              │
              ▼
 4. SRE & Observability  ──► (Configura OpenTelemetry, métricas, logs JSON e painéis do Grafana)
              │
              ▼
 5. QA E2E Specialist    ──► (Gera os testes baseados em Page Objects varrendo a UI e rotas)
              │
              ▼
 6. Security Guardian    ──► (Valida a esteira completa contra brechas antes do commit/deploy)
```

```mermaid
flowchart TD
  PedidoInicial([Pedido Inicial])
  Architect0[["0. Software Architect<br/>(Árvore, tsconfig, package.json)"]]
  NestJS1[["1. NestJS Developer<br/>(Backend & Contratos API)"]]
  Nextjs2[["2. Nextjs Developer<br/>(Interface Web)"]]
  Docker3[["3. Docker Specialist<br/>(Multi-stage & Compose)"]]
  SRE4[["4. SRE & Observability<br/>(OpenTelemetry & Grafana)"]]
  QA5[["5. QA E2E Specialist<br/>(Testes Page Objects)"]]
  Security6[["6. Security Guardian<br/>(Validação Segurança)"]]

  PedidoInicial --> Architect0 --> NestJS1 --> Nextjs2 --> Docker3 --> SRE4 --> QA5 --> Security6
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