# Veridit — Sistema de Microsserviços

Plataforma para compra de créditos e registro de conteúdo digital (ocorrências), implementada como
um sistema de microsserviços, atendendo aos 15 requisitos funcionais do projeto.

## Arquitetura

```
Browser → nginx (gateway, porta 80) → auth-service (3001)
                                     → payment-service (3002) → RabbitMQ → notification-service
                                     → content-service (3003) ----^
```

- **gateway** (nginx): único ponto de entrada HTTP, serve o frontend estático e faz proxy reverso
  para `/api/auth`, `/api/payments` e `/api/content`. As portas internas dos serviços (3001/3002/3003)
  não são expostas ao host.
- **auth-service**: Node/Express + PostgreSQL (`db_auth`) + bcrypt + JWT. Cadastro, login, logout e
  recuperação de senha.
- **payment-service**: Node/Express + PostgreSQL (`db_payment`) + RabbitMQ (publisher) + circuit
  breaker (`opossum`) para a integração com Mercado Pago. Catálogo de créditos e checkout.
- **content-service**: Node/Express + PostgreSQL (`db_content`) + upload de arquivos (`multer`) +
  geração de PDF (`pdfkit`) e ZIP (`archiver`). Ciclo de vida do registro de conteúdo.
- **notification-service**: consumidor RabbitMQ (com Dead Letter Queue) que envia (ou simula, via
  `nodemailer` JSON transport) os emails de confirmação.
- **RabbitMQ**: broker de eventos assíncronos entre os serviços (exchange `veridit.events`, tipo topic).
- Cada serviço de domínio (auth, payment, content) tem seu **próprio banco de dados isolado**.

## Como executar

Pré-requisitos: Docker e Docker Compose.

```bash
docker compose up --build
```

Acesse: `http://localhost`

- `creditos.html` — catálogo de créditos (página inicial)
- `cadastro.html` — REQ01
- `login.html` — REQ03 (com link "Esqueceu sua senha?" → REQ02)
- `checkout.html` — REQ05 / REQ06
- `registros.html` — REQ08, REQ09, REQ11, REQ12
- `registro-detalhe.html` — REQ13, REQ14, REQ15

O painel de administração do RabbitMQ fica em `http://localhost:15672` (guest/guest).

## Rastreabilidade dos requisitos

| REQ | Descrição | Serviço | Endpoint |
|---|---|---|---|
| REQ01 | Cadastrar Usuário | auth-service | `POST /api/auth/register` |
| REQ02 | Recuperar Senha | auth-service | `POST /api/auth/forgot-password`, `POST /api/auth/reset-password` |
| REQ03 | Logar no Sistema | auth-service | `POST /api/auth/login` |
| REQ04 | Sair do Sistema | auth-service | `POST /api/auth/logout` (+ limpeza de sessão no client) |
| REQ05 | Comprar Créditos | payment-service | `GET /api/payments/packages`, `POST /api/payments/checkout` |
| REQ06 | Efetuar Pagamento de Créditos | payment-service | `POST /api/payments/checkout` (pix / card / mercadopago) |
| REQ07 | Confirmar pagamento por email | payment-service → RabbitMQ → notification-service | evento `payment.confirmed` |
| REQ08 | Iniciar Registro de conteúdo | content-service | `POST /api/content/registros` |
| REQ09 | Concluir gravação de conteúdo | content-service | `PATCH /api/content/registros/:id/concluir-gravacao` |
| REQ10 | Confirmar gravação por email | content-service → RabbitMQ → notification-service | evento `content.recording.completed` |
| REQ11 | Concluir captura de Tela / Confirmar por email | content-service → RabbitMQ → notification-service | `PATCH /api/content/registros/:id/concluir-captura`, evento `content.capture.completed` |
| REQ12 | Listar Registros realizados | content-service | `GET /api/content/registros` |
| REQ13 | Visualizar Detalhes dos Registros | content-service | `GET /api/content/registros/:id` |
| REQ14 | Gerar Relatório do Registro | content-service | `GET /api/content/registros/:id/relatorio` (PDF) |
| REQ15 | Gerar Arquivo zip do Registro | content-service | `GET /api/content/registros/:id/zip` |

## Decisões de arquitetura relevantes

- **Bancos isolados por serviço**: `db_auth`, `db_payment` e `db_content`, garantindo baixo
  acoplamento entre os domínios.
- **Comunicação assíncrona via RabbitMQ**: emails de confirmação (REQ07, REQ10, REQ11) e o fluxo
  de recuperação de senha (REQ02) são publicados como eventos e consumidos pelo
  `notification-service`, desacoplando o fluxo síncrono do envio de email.
- **Resiliência**: a publicação de eventos nunca derruba a requisição principal (try/catch isolado
  nos publishers); o `notification-service` usa uma Dead Letter Queue para mensagens que falham no
  processamento, evitando perda de eventos.
- **Circuit breaker (`opossum`)** protege a chamada externa ao Mercado Pago com timeout de 3s e
  fallback para um checkout simulado, evitando que uma falha do gateway externo derrube o checkout.
- **Sem credenciais externas obrigatórias**: por padrão, o `notification-service` usa o transporte
  `jsonTransport` do `nodemailer` (loga o conteúdo do email no console) e o `payment-service` aceita
  `MERCADOPAGO_ACCESS_TOKEN` vazio (cai no fallback simulado). Para integração real, basta preencher
  as variáveis de ambiente `SMTP_*` e `MERCADOPAGO_ACCESS_TOKEN` no `docker-compose.yml`.

## Observação sobre "gravação/captura de conteúdo" (REQ08–REQ15)

Os requisitos pedem a captura de uma tela de site ou vídeo de navegação. Como não há, no ambiente
deste projeto, acesso a uma ferramenta real de gravação de tela do navegador do usuário, o
`content-service` foi implementado para **receber o arquivo já gravado pelo usuário (upload)** e
gerenciar todo o ciclo de vida do registro (início, conclusão de gravação, conclusão de captura,
notificações, listagem, detalhamento, relatório em PDF e empacotamento em ZIP). Em uma evolução do
projeto, o upload poderia ser substituído por uma integração com a MediaRecorder API do navegador.
