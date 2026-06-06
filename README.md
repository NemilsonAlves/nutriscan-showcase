# NutriScan IA — Plataforma SaaS de Nutrição Inteligente

Este repositório contém a documentação da arquitetura e a demonstração visual pública da plataforma **NutriScan**.

## 📊 Visão Geral
O NutriScan é um ecossistema SaaS completo que integra nutricionistas e pacientes por meio de IA generativa e automação de mensagens. A plataforma analisa hábitos alimentares, gera relatórios automáticos, monta planos alimentares e realiza acompanhamento clínico interativo via WhatsApp.

-   **Frontend:** Painel administrativo corporativo para nutricionistas (Next.js 16, Tailwind CSS).
-   **Go Kernel:** Kernel central de alta performance escrito em Go, responsável pelo processamento de transações, RLS bypass e controle de concorrência.
-   **AI-Brain:** Serviço em Python (FastAPI, LangChain, Groq/OpenAI) focado em inteligência nutricional, análise de imagens de pratos e extração de nutrientes.
-   **Integração:** Evolution API v2 para roteamento de WhatsApp e Pagar.me para cobranças recorrentes (assinaturas).

---

## 🔗 Demonstração Interativa
Acesse a vitrine funcional hospedada no GitHub Pages:
👉 **[Demonstração Visual do NutriScan ↗](https://NemilsonAlves.github.io/nutriscan-showcase/)**

---

## 🏗️ Arquitetura do Sistema
```mermaid
graph TD
    A[Portal Next.js] -->|APIs / Webhooks| B(Go Kernel)
    C[Paciente WhatsApp] -->|Evolution API| B
    B -->|Orquestração| D(AI-Brain Python)
    B -->|Dados Clínicos| E[(Supabase PostgreSQL)]
    D -->|Agente Cognitivo| F[OpenAI / Groq API]
    B -->|Assinaturas / Pagamentos| G[Pagar.me API]
```

---

## 🔒 Aviso de Propriedade e Código Privado
> [!IMPORTANT]
> O código-fonte de backend, roteamento de IA e integrações financeiras deste projeto é privado devido a questões de propriedade intelectual, segredos comerciais e conformidade com RLS clínico do Supabase. O repositório atual serve para apresentar a estrutura conceitual do sistema a recrutadores e parceiros.
