# Vacatio — MVP Spec

> SaaS multitenant para escritórios de advocacia

## Visão Geral

Vacatio é uma plataforma SaaS multitenant voltada para advogados e escritórios de advocacia. Cada tenant é um escritório isolado, com seus próprios dados, usuários e configurações.

---

## Arquitetura Multitenant

- Isolamento por `tenant_id` em todas as entidades
- Autenticação JWT com claims de tenant
- Planos de assinatura por tenant (Free, Pro, Enterprise)
- Backend: Go (API REST)
- Frontend: a definir (React ou Next.js sugerido)
- Banco: PostgreSQL com row-level isolation por tenant

---

## Módulos do MVP

### 1. Autenticação & Tenants
- Cadastro de escritório (tenant)
- Login/logout com JWT
- Convite de usuários ao tenant
- Papéis: Admin, Advogado, Assistente

### 2. Cadastro de Clientes
- Formulário completo de pessoa física/jurídica
- **OCR de documentos**: arrastar CNH, RG ou comprovante de endereço → preenchimento automático dos campos
- Campos manuais complementares
- Histórico de alterações por cliente

### 3. Agenda & Processos
- Vinculação de processos por cliente
  - Número do processo
  - Data de protocolo
  - Status / andamento
- Integração futura com **eProc** (scraping ou API oficial)
- Visualização em calendário e lista

### 4. Honorários
- Cadastro de contrato de honorários por cliente
- Anexo do contrato assinado (PDF)
- Formas de pagamento:
  - Pix
  - Cartão de crédito (parcelado — nº de parcelas)
  - Boleto
  - Contrato fixo
- Painel de recebimentos: em aberto, recebido, atrasado

### 5. Arquivos & Documentos
- Upload de arquivos por cliente: procurações, declarações, provas, áudios, vídeos
- Organização por tipo e data
- Preview de PDF e imagens no browser
- Armazenamento: S3-compatible (MinIO local ou AWS S3)

### 6. Jurisprudência
- Pasta de jurisprudências do escritório
- Catalogação por área do direito (ex: Trabalhista, Cível, Criminal)
- Busca full-text por palavras-chave
- Upload de PDF ou texto

### 7. Audiências & Agendamentos
- Cadastro de audiências vinculadas a processo/cliente
- Notificação por e-mail/push com antecedência configurável (ex: 24h, 1h antes)
- Integração futura com Google Calendar

### 8. Publicações DJEN
- Busca de publicações no Diário da Justiça Eletrônico Nacional
- Fonte: https://comunica.pje.jus.br
- Busca por número da OAB:
  - Formato com zero: `RS096674`, `SC068503A`
  - Formato sem zero: `RS96674`, `SC68503A`
- Monitoramento automático: busca diária e notifica se houver publicação nova

---

## Roadmap MVP (fases)

| Fase | Escopo | Estimativa |
|------|--------|------------|
| 1 | Auth + Tenants + Cadastro de Clientes (sem OCR) | 3 semanas |
| 2 | Agenda + Processos + Honorários | 3 semanas |
| 3 | Arquivos + Jurisprudência | 2 semanas |
| 4 | OCR de documentos + DJEN | 2 semanas |
| 5 | Audiências + Notificações | 2 semanas |

---

## Stack Sugerida

| Camada | Tecnologia |
|--------|-----------|
| Backend | Go (Fiber ou Chi) |
| Banco | PostgreSQL |
| Auth | JWT + refresh token |
| Storage | MinIO / AWS S3 |
| OCR | Tesseract ou Google Vision API |
| Frontend | Next.js + Tailwind |
| Infra | Docker Compose (dev) / Railway ou Fly.io (prod) |

---

## Considerações de Segurança

- Todos os endpoints exigem autenticação
- Isolamento estrito de dados por tenant (sem cross-tenant)
- Upload de arquivos com validação de tipo e tamanho
- Logs de auditoria por ação sensível

---

_Spec inicial gerada em 2026-04-17. Sujeito a revisão com o cliente._
