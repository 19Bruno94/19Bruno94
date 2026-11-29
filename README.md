<h1 align="center">Bruno</h1>

<p align="center">
  <b>Data Technician · Telecom Infrastructure · Mobile &amp; Web Development</b><br>
  São Paulo, Brasil
</p>

<p align="center">
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black">
  <img alt="HTML5" src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white">
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
  <img alt="Android" src="https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white">
  <img alt="Supabase" src="https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white">
  <img alt="Vercel" src="https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white">
  <img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white">
</p>

---

### Perfil

Técnico de dados em infraestrutura de telecomunicações, com atuação em campo: redes ópticas (FTTx), configuração de switches de acesso e agregação, roteadores e gateways de voz SIP.
Desenvolvo aplicações mobile e web que digitalizam processos operacionais e financeiros, com foco em segurança, baixo custo de operação e atualização contínua sem intervenção do usuário.

### Competências técnicas

| Área | Tecnologias e práticas |
|---|---|
| **Redes e telecom** | Fibra óptica, switching (Datacom, Fiberhome, Raisecom), roteamento (MikroTik), gateways VoIP/SIP |
| **Front-end** | HTML, CSS, JavaScript (vanilla), PWA, Service Workers |
| **Mobile** | Android nativo (WebView híbrido), autenticação biométrica, distribuição de APK |
| **Back-end e dados** | PostgreSQL, Supabase (Auth, RLS, RPC, Edge Functions), Serverless Functions na Vercel |
| **Segurança** | Row Level Security, sessão em cookie HttpOnly, criptografia AES-256-GCM, rate limiting, CAPTCHA (Cloudflare Turnstile), validação de entrada |
| **DevOps** | GitHub Actions, GitHub Pages, deploy contínuo, backup automatizado com teste de restauração |

---

### Projetos

#### Pontos vs Produção
Aplicação para técnicos de campo acompanharem produção mensal e pontuação por tipo de serviço, com cálculo automático de faixas de pagamento.
- Arquitetura híbrida: PWA + app Android nativo com WebView e ponte para exportação de PDF/CSV
- Sincronização em nuvem com Supabase e isolamento de dados por usuário via RLS
- Painel administrativo, autenticação biométrica e proteção anti-bot no login
- Atualização automática via GitHub Pages com controle de versão

`Android` `PWA` `Supabase` `PostgreSQL`

#### Orçamento
Sistema de gestão financeira doméstica: despesas fixas, cartões, parcelamentos e receitas, com saldo acumulado e projeção de meses futuros.
- Simulação de compras sem persistência e relatórios exportáveis (CSV/PDF)
- Controle de acesso por papéis (administrador, editor, leitor) gerenciado dentro do app e aplicado no banco
- Cadastro restrito por código de convite, autenticação biométrica e CAPTCHA
- Integração somente leitura com saldo bancário via Open Finance

`Android` `PWA` `Supabase` `Edge Functions`

#### Revenda Consignada *(privado)*
Plataforma mobile-first para revenda de roupas em consignação: estoque, ponto de venda, contas a receber e recibos via WhatsApp.
- Leitura de código de barras e OCR de etiquetas pela câmera
- Regras de negócio no banco (comissão por trigger, vendas transacionais com trava de estoque)
- API serverless com validação de esquema, rate limiting e dados sensíveis criptografados
- Interface com acessibilidade para usuário idoso

`Vercel` `Serverless` `Supabase` `PostgreSQL`

#### Backup Supabase *(privado)*
Pipeline de backup diário dos bancos de produção para armazenamento em nuvem, com teste mensal de restauração.
- Execução agendada em GitHub Actions, sem custo de infraestrutura
- Isolamento de falhas por banco, timeouts e mascaramento de credenciais nos logs
- Verificação automática de políticas de segurança após restauração

`GitHub Actions` `PostgreSQL` `Shell`

---

<p align="center"><sub>Interesse em automação de processos, infraestrutura de redes e aplicações seguras de baixo custo.</sub></p>
