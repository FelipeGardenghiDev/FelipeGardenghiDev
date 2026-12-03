<div align="center">

# Felipe Gardenghi
### Desenvolvedor Backend / Full-Stack | Engenharia de Software, Ciência de Dados & IA

[![Portfólio](https://img.shields.io/badge/🌐_Portfólio_Online-felipegardenghi.com.br-6366f1?style=for-the-badge)](https://felipegardenghi.com.br/tech)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/felipegardenghi/)
[![Currículo PDF](https://img.shields.io/badge/📄_Download_CV-PDF-059669?style=for-the-badge)](https://felipegardenghi.com.br/resume/felipe-gardenghi-cv.pdf)
[![E-mail](https://img.shields.io/badge/E--mail-felipegg.dev%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:felipegg.dev@gmail.com)

<br/>

> *"Desenvolvo microsserviços distribuídos, aplicações web escaláveis e soluções de Ciência de Dados & Machine Learning — integrando sistemas legados e ERPs corporativos a arquiteturas modernas, combinando rigor técnico com visão pragmática de negócio."*

</div>

---

### 👨‍💻 Sobre Mim & Trajetória Profissional

- 💼 **Experiência Corporativa:** **Desenvolvedor de Software (Estágio)** na **Nova Smar S/A (12/2024 – 12/2026 · 2 anos completos)**, onde desenvolvi e implantei em produção um **Dashboard Financeiro e de Automação ERP** em intranet (PHP, JavaScript, Oracle Database 12c, OCI8 parametrizado anti-SQL Injection, TOTVS Protheus e MySQL), além de triggers e procedures PL/SQL para automação de rotinas, relatórios contábeis e de estoque que viabilizaram a conclusão do inventário corporativo em tempo recorde em 2025 e suporte técnico sistêmico (N2).
- 🎓 **Formação Acadêmica & Certificações:** Graduando em **Bacharelado em Ciência de Dados** pela **UNIVESP** (*Universidade Virtual do Estado de São Paulo* — previsão de conclusão: **Junho/2027**), com **+400h em certificações técnicas** (Oracle Database, PHP/Laravel, React/Front-End, Power BI, CI/CD, QA & Microsserviços).
  - **Backend & Microsserviços:** C# / .NET 8 (ASP.NET Core Web API, Entity Framework Core, Dapper, Clean Architecture, CQRS, `System.Threading.Channels`), Java 21 LTS (Spring Boot 3, Arquitetura Hexagonal, Virtual Threads / Loom), resiliência distribuída com **Transactional Outbox Pattern**, **Resilience4j Circuit Breaker**, **Flyway Database Migrations**, Domain-Driven Design (DDD & Value Objects), **Terraform (IaC na AWS)**, mensageria com RabbitMQ, cache atômico em Redis Lua, observabilidade com Prometheus/Micrometer e Docker/Testcontainers.
  - **Frontend & Mobile:** React 19, Next.js 16 (App Router), Angular 19 (Signals & Web Workers), TypeScript, Tailwind CSS v4, **Capacitor 8 (Android Nativo)**, aritmética de precisão arbitrária (**Decimal.js**), gráficos em **Canvas GPU TradingView** a 60 FPS, simulação **Monte Carlo via Web Workers**, streaming **SSE**, Zustand, Zod e pirâmide de testes automatizados (**Vitest, Playwright E2E, xUnit e JUnit 5**).
  - **Ciência de Dados & IA:** Python 3.11 (LightGBM, SHAP Explainable AI, Scikit-Learn, Pandas, NumPy), Web Scraping automatizado, APIs de inferência com FastAPI + Pydantic v2, conteinerização Docker, IaC com Terraform na AWS, dashboards em Streamlit, Visão Computacional (Google MediaPipe Hands) e integração de LLMs (Google Gemini API).
- 📈 **Bagagem Empreendedora & Visão de Negócio:** 5 anos liderando operação própria no e-commerce (**Mercadolíder** em menos de 1 ano), gerenciando precificação, análise de margem, tráfego pago e atendimento — vivência prática que orienta cada decisão técnica para impacto real de negócio.
- 🌍 **Idiomas:** Português (Nativo) · Inglês (B2 – Intermediário Avançado) · Alemão (A1 – Básico).

---

### 🚀 Projetos Públicos & Cases em Destaque

| Projeto | Descrição & Destaques Técnicos | Tecnologias | Links |
| :--- | :--- | :--- | :---: |
| 🏢 **Dashboard Financeiro & Automação ERP** | **Case Corporativo em Produção (Nova Smar S/A):** Sistema web intranet multiusuário e auditável integrado ao ERP TOTVS Protheus e Oracle DB. Substituiu planilhas manuais por fluxo de caixa diário/mensal automatizado, triggers/procedures PL/SQL e relatórios de estoque que viabilizaram o inventário recorde de 2025. | `PHP` `Oracle PL/SQL` `TOTVS Protheus` `MySQL` `JavaScript` | 🔒 *Código Proprietário (Nova Smar S/A)* |
| 🛡️ **Fraud Detection & Risk Engine API** *(Ecossistema FinRisk)* | Plataforma corporativa de prevenção a fraudes em tempo real (<10ms) sob **Arquitetura Hexagonal (Ports & Adapters)**, **Java 21 Virtual Threads (Loom)** e **9 ADRs formais**. Esteira determinística com **7 regras** (*Impossible Travel* via Haversine, Z-Score comportamental e *Smurfing/Structuring*), **Resilience4j Circuit Breaker**, **Redis ZSET com script Lua atômico**, **Flyway**, **Transactional Outbox (ACID)**, **Testcontainers**, **Prometheus/Micrometer**, **Terraform AWS** e **46+ testes automatizados (100% passing)**. | `Java 21` `Spring Boot 3` `Hexagonal` `Virtual Threads` `Resilience4j` `Flyway` `Testcontainers` `Outbox` `Redis Lua` `Prometheus` `JaCoCo (46+)` | [Código](https://github.com/FelipeGardenghiDev/fraud-detection-api) |
| 📦 **Order Processing API (.NET 8 & CQRS)** *(Ecossistema FinRisk)* | API corporativa em **.NET 8 (C# 12)** com **Clean Architecture**, **5 ADRs formais** e padrão híbrido **CQRS**: **Entity Framework Core** para escrita transacional com invariantes de domínio e **Dapper** para leituras analíticas de alta performance. Enfileiramento assíncrono via **`System.Threading.Channels`** + **`BackgroundService`**, integração resiliente ao motor antifraude em Java 21 e **28 testes automatizados com xUnit, FluentAssertions e NSubstitute**. | `C# 12` `.NET 8` `EF Core` `Dapper` `Clean Arch` `Channels` `Worker` `xUnit (28)` `5 ADRs` | [Código](https://github.com/FelipeGardenghiDev/order-processing-api) |
| 🏛️ **FinRisk Operations Hub (Angular 19)** *(Ecossistema FinRisk · 19 ADRs · 98+ testes no ecossistema)* | Cockpit corporativo em **Angular 19** unificando os microsserviços **Order Processing API (.NET 8)** e **Fraud Detection Engine (Java 21)**. Arquitetura reativa com **Signals** e Standalone Components, simulação paralela **Monte Carlo via Web Worker a 60 FPS**, **5 ADRs formais**, **24 testes Vitest** e containerização **Docker Multi-Stage com Nginx Alpine**. | `Angular 19` `TypeScript` `Signals` `Web Workers` `Vitest (24)` `Docker Nginx` `5 ADRs` `REST APIs` | [Código](https://github.com/FelipeGardenghiDev/finrisk-operations-hub) |
| 🌾 **AgroFinance RWA Banking Dashboard** | Plataforma bancária corporativa de custódia de Real World Assets (RWA) e crédito rural (CPR Digital) para o agronegócio, orientada por **9 ADRs**. Aritmética de precisão arbitrária (**Decimal.js**), gráficos **TradingView Canvas a 60 FPS**, simulação **Monte Carlo (1.000 iterações) via Web Worker**, simulador **What-If**, **Dossiê Bancário com SHA-256**, streaming **SSE**, exportação para ERPs agrícolas (**TOTVS Agro / Siagri**) e **130 testes Vitest + 8 suítes E2E no Playwright (100% passing)**. | `Next.js 16` `React 19` `TypeScript` `Decimal.js` `TradingView` `Web Workers` `Vitest (130)` `Playwright (8 E2E)` `Zustand` | [Demo](https://agrofinance-dashboard-dev.vercel.app/dashboard) · [Código](https://github.com/FelipeGardenghiDev/agrofinance-dashboard) |
| 🏛️ **Sertãozinho Digital** | Portal cívico municipal e app PWA/Android nativo para centralização de serviços públicos de Sertãozinho/SP. Web scraping dinâmico para vagas do PAT e editais, mapa interativo com rotas GPS (UPAs, Ecopontos) e pipeline de CI/CD no GitHub Actions com compilação de APK Android nativo via Gradle. | `React 19` `TypeScript` `Capacitor 8` `Android Nativo` `Leaflet GPS` `Web Scraping` `CI/CD` | [Código](https://github.com/FelipeGardenghiDev/sertaozinho-digital) |
| 🏡 **Imóveis Pricing ML — Inteligência Imobiliária** | Pipeline End-to-End de Ciência de Dados & MLOps para precificação e arbitragem imobiliária na Grande Ribeirão Preto/SP (+1.100 anúncios reais). Modelo LightGBM ($R^2 = 0.835$), explicabilidade auditada com **SHAP (XAI)**, serving via **FastAPI + Pydantic v2**, Docker multi-stage, **Terraform AWS**, CI/CD com Pytest e Radar de Oportunidades em Streamlit. | `Python 3.11` `FastAPI` `LightGBM` `SHAP` `Docker` `Terraform AWS` `Streamlit` `Pytest` | [Código](https://github.com/FelipeGardenghiDev/imoveis-pricing-ml) |
| 🎵 **VisuChord — Síntese por Visão Computacional** | Aplicação web que transforma a webcam em um instrumento musical polifônico em tempo real a 60 FPS. Rastreamento de 21 pontos anatômicos das mãos via Google MediaPipe na GPU (WebGL/Wasm), síntese harmônica cromática com Tone.js e visualizador interativo. | `React 19` `Vite 8` `Google MediaPipe` `Tone.js` `WebGL` `TypeScript` | [Código](https://github.com/FelipeGardenghiDev/visuchord) |
| 🎸 **Website Banda Revanche** | Website institucional oficial em produção para cliente real. Arquitetura moderna em Next.js 16 App Router, dados estruturados Schema.org (`MusicGroup`) para SEO no Google, player Spotify e agenda dinâmica. | `Next.js 16` `React 19` `TypeScript` `Tailwind CSS v4` `SEO Schema.org` | [Website](https://bandarevanche.com.br) · [Código](https://github.com/FelipeGardenghiDev/revanche-website) |
| 🎛️ **Underground Tools — DSP Audio Suite & Plugins** | Suíte de plugins de áudio e ferramentas de estúdio com motor DSP em tempo real em **C++17 puro** (zero alocações no loop crítico de renderização). Simulador valvulado com tone stack analógico passivo (*MidwestAmp*), afinador vocal de baixa latência baseado no algoritmo **YIN** (*CryTune*), wrapper nativo **CLAP** para DAWs e CI/CD Multi-OS. | `C++17` `DSP Audio` `CLAP SDK` `CMake` `Next.js 16` `Tailwind v4` `CI/CD Multi-OS` | [Código](https://github.com/FelipeGardenghiDev/underground-tools) |
| 🧠 **A.T.L.A.S. (Life OS / Executivo IA)** | Assistente inteligente integrado a Telegram, WhatsApp e Painel Web para gestão pessoal, financeira e de estúdio. Desenvolvido com Python, FastAPI, inteligência artificial multimodal com Google Gemini 2.0 Flash, agendamento assíncrono e persistência relacional. | `Python` `FastAPI` `Google Gemini 2.0` `Telegram Bot API` `Supabase PostgreSQL` | 🔒 *Repositório Privado (Uso Pessoal)* |


---

### 🛠️ Stack Tecnológica & Habilidades

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>⚙️ Backend & Microsserviços</h4>
      <div>
        <img src="https://img.shields.io/badge/C%23-239120?style=flat-square&logo=csharp&logoColor=white" alt="C#" />
        <img src="https://img.shields.io/badge/.NET_8_LTS-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt=".NET 8" />
        <img src="https://img.shields.io/badge/ASP.NET_Core-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt="ASP.NET Core" />
        <img src="https://img.shields.io/badge/Entity_Framework_Core-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt="EF Core" />
        <img src="https://img.shields.io/badge/Dapper_(Micro--ORM)-005571?style=flat-square" alt="Dapper" />
        <img src="https://img.shields.io/badge/Java_21-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java 21" />
        <img src="https://img.shields.io/badge/Spring_Boot_3-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot 3" />
        <img src="https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white" alt="PHP" />
        <img src="https://img.shields.io/badge/Laravel-FF2D20?style=flat-square&logo=laravel&logoColor=white" alt="Laravel" />
        <img src="https://img.shields.io/badge/Python_3.11-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
        <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
        <img src="https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white" alt="RabbitMQ" />
        <img src="https://img.shields.io/badge/REST_APIs-005571?style=flat-square" alt="REST APIs" />
      </div>
    </td>
    <td width="50%" valign="top">
      <h4>🎨 Frontend & Web Moderna</h4>
      <div>
        <img src="https://img.shields.io/badge/React_19-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React 19" />
        <img src="https://img.shields.io/badge/Next.js_16-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js 16" />
        <img src="https://img.shields.io/badge/Angular_19-DD0031?style=flat-square&logo=angular&logoColor=white" alt="Angular 19" />
        <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
        <img src="https://img.shields.io/badge/JavaScript_ES6+-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript" />
        <img src="https://img.shields.io/badge/Tailwind_CSS_v4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS v4" />
        <img src="https://img.shields.io/badge/Zustand-443E38?style=flat-square" alt="Zustand" />
        <img src="https://img.shields.io/badge/Decimal.js-Precis%C3%A3o_Arbitr%C3%A1ria-green?style=flat-square" alt="Decimal.js" />
        <img src="https://img.shields.io/badge/TradingView_Canvas-GPU_60FPS-blue?style=flat-square" alt="TradingView" />
        <img src="https://img.shields.io/badge/Web_Workers-Monte_Carlo_Async-orange?style=flat-square" alt="Web Workers" />
        <img src="https://img.shields.io/badge/SSE-Server--Sent_Events-teal?style=flat-square" alt="SSE" />
        <img src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite" />
      </div>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>🤖 Ciência de Dados & IA</h4>
      <div>
        <img src="https://img.shields.io/badge/Machine_Learning-FF6F00?style=flat-square" alt="Machine Learning" />
        <img src="https://img.shields.io/badge/LightGBM-FFA500?style=flat-square" alt="LightGBM" />
        <img src="https://img.shields.io/badge/SHAP_(XAI)-00A389?style=flat-square" alt="SHAP" />
        <img src="https://img.shields.io/badge/Scikit--Learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" alt="Scikit-Learn" />
        <img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="Pandas" />
        <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy" />
        <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit" />
        <img src="https://img.shields.io/badge/Google_MediaPipe-0097A7?style=flat-square&logo=google&logoColor=white" alt="MediaPipe" />
        <img src="https://img.shields.io/badge/Google_Gemini_API-4285F4?style=flat-square&logo=google&logoColor=white" alt="Gemini API" />
      </div>
    </td>
    <td width="50%" valign="top">
      <h4>🗄️ Bancos de Dados & Caching</h4>
      <div>
        <img src="https://img.shields.io/badge/Oracle_PL%2FSQL-F80000?style=flat-square&logo=oracle&logoColor=white" alt="Oracle PL/SQL" />
        <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
        <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL" />
        <img src="https://img.shields.io/badge/SQL_Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white" alt="SQL Server" />
        <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis" />
        <img src="https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white" alt="Supabase" />
        <img src="https://img.shields.io/badge/Triggers_%26_Procedures-333333?style=flat-square" alt="Triggers & Procedures" />
      </div>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>🧪 Cloud, DevOps & Testes</h4>
      <div>
        <img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=white" alt="AWS" />
        <img src="https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white" alt="Terraform" />
        <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
        <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions" />
        <img src="https://img.shields.io/badge/xUnit-512BD4?style=flat-square" alt="xUnit" />
        <img src="https://img.shields.io/badge/JUnit_5-25A162?style=flat-square&logo=junit5&logoColor=white" alt="JUnit 5" />
        <img src="https://img.shields.io/badge/JaCoCo-005571?style=flat-square" alt="JaCoCo" />
        <img src="https://img.shields.io/badge/Testcontainers-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Testcontainers" />
        <img src="https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white" alt="Vitest" />
        <img src="https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white" alt="Playwright" />
        <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git" />
        <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux" />
        <img src="https://img.shields.io/badge/Swagger_%2F_OpenAPI-85EA2D?style=flat-square&logo=swagger&logoColor=black" alt="Swagger" />
      </div>
    </td>
    <td width="50%" valign="top">
      <h4>🏗️ Arquitetura, Mobile & ERP Corporativo</h4>
      <div>
        <img src="https://img.shields.io/badge/Clean_Architecture-00599C?style=flat-square" alt="Clean Architecture" />
        <img src="https://img.shields.io/badge/Hexagonal_Architecture-1E3A8A?style=flat-square" alt="Hexagonal Architecture" />
        <img src="https://img.shields.io/badge/DDD_%26_CQRS-0F766E?style=flat-square" alt="DDD & CQRS" />
        <img src="https://img.shields.io/badge/Capacitor_8-119EFF?style=flat-square&logo=capacitor&logoColor=white" alt="Capacitor 8" />
        <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white" alt="Kotlin" />
        <img src="https://img.shields.io/badge/C%2FC%2B%2B17-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C/C++17" />
        <img src="https://img.shields.io/badge/TOTVS_Protheus-003366?style=flat-square" alt="TOTVS Protheus" />
        <img src="https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black" alt="Power BI" />
      </div>
    </td>
  </tr>
</table>

---

<div align="center">
  
**📬 Vamos conversar sobre oportunidades, desafios técnicos e novos projetos?**

[LinkedIn](https://www.linkedin.com/in/felipegardenghi/) • [Portfólio Oficial](https://felipegardenghi.com.br/tech) • [felipegg.dev@gmail.com](mailto:felipegg.dev@gmail.com)

</div>
