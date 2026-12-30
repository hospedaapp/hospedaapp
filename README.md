<div align="center">

<a href="https://host.hospeda.app">
  <img src="./assets/banner.svg" alt="Hospeda App Soluções — Plataforma Cloud PaaS Brasileira" width="100%" />
</a>

<br />

[![Portal](https://img.shields.io/badge/Portal-host.hospeda.app-b9ef55?style=for-the-badge&logo=googlechrome&logoColor=071b33)](https://host.hospeda.app)
[![Documentação](https://img.shields.io/badge/Documenta%C3%A7%C3%A3o-Docs-56d8ef?style=for-the-badge&logo=readthedocs&logoColor=071b33)](https://host.hospeda.app/docs)
[![Planos](https://img.shields.io/badge/Planos%20em%20Reais-30%20Dias%20Gr%C3%A1tis-071b33?style=for-the-badge&logo=docker&logoColor=b9ef55)](https://host.hospeda.app/planos-e-precos)
[![Ferramentas](https://img.shields.io/badge/15%20Ferramentas-Gr%C3%A1tis-0d2e52?style=for-the-badge&logo=gnubash&logoColor=56d8ef)](https://host.hospeda.app/ferramentas)
[![Instagram](https://img.shields.io/badge/Instagram-@hospeda__app-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/hospeda_app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Hospeda%20App-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/company/hospeda-app-solucoes)

</div>

---

## Sobre a Hospeda App Soluções

A **[Hospeda App](https://host.hospeda.app)** é uma plataforma **Cloud PaaS brasileira** construída para desenvolvedores, startups e empresas que querem publicar **containers Docker, stacks Compose e microsserviços** com baixa latência em **São Paulo (`sa-east-1`)**, **preço fixo em Reais** e infraestrutura completa pronta para produção — sem complexidade de DevOps manual e sem surpresas com dólar na fatura.

- **Deploy em minutos:** suba via imagem Docker, GitHub/GitLab (CI/CD automático) ou `docker-compose.yml` com SSL automático Let's Encrypt.
- **Serviços Cloud Gerenciados nativos:** Filas Assíncronas (**Task**), Mensageria Durável (**Pub/Sub NATS + JetStream**), Notificações Fan-out (**SNS**) e **Object Storage S3** compatível com AWS Signature V4.
- **Segurança multi-tenant desde a base:** redes Docker isoladas por conta, gateways internos exclusivos (`:4223` com bloqueio externo `403`), proteção Anti-SSRF, assinaturas **HMAC-SHA256**, 2FA e conformidade LGPD.

---

## Repositórios Oficiais de Validação End-to-End (`GET /test`)

Cada repositório abaixo é um projeto leve em **Go 1.24 (stdlib puro, imagem Alpine ~12 MB)** pronto para subir direto na Hospeda App. Todos expõem uma rota pública **`GET /test`** (dashboard HTML + `?format=json`) que valida ao vivo conectividade interna, isolamento de segurança, execução real e exibe diagnósticos detalhados em caso de falha.

| Serviço | Repositório | Rota de Validação | O que testa ao vivo |
| :--- | :--- | :---: | :--- |
| ⏱️ **Task** | [`hospeda-test-task`](https://github.com/hospedaapp/hospeda-test-task) | `GET /test` | DNS/TCP `task-http:4223`, bloqueio externo `403`, token inválido, `CreateTask` + entrega real com HMAC-SHA256, agendamento (`delaySeconds`), deduplicação e `BufferTask`. |
| 📡 **Pub/Sub** | [`hospeda-test-pubsub`](https://github.com/hospedaapp/hospeda-test-pubsub) | `GET /test` | Handshake/auth NATS TCP (`pubsub:4222`) em account isolada, gateway HTTP (`pubsub-http:4223`), bloqueio externo `403`, `Publish`, `Pull → Nack → Pull → Ack` e receptor Push HMAC. |
| 🔔 **SNS** | [`hospeda-test-sns`](https://github.com/hospedaapp/hospeda-test-sns) | `GET /test` | DNS/TCP `sns-http:4223`, bloqueio externo `403`, token inválido `401`, publicação Fan-out (1→N) com espelho JetStream, entrega real em `/webhook/sns` + validação HMAC-SHA256 e Filter Policy. |
| 🪣 **Storage S3** | [`hospeda-test-storage-s3`](https://github.com/hospedaapp/hospeda-test-storage-s3) | `GET /test` | DNS/TCP `s3:3900`, `PUT`/`HEAD`/`ListObjectsV2`/`GET` com integridade SHA-256, `Presigned GET URL` (SigV4) e `DELETE` + confirmação `404`. |

---

## Ecossistema da Plataforma

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🐳 Compute &amp; Deploy</h3>
      <ul>
        <li><strong>Containers Web &amp; Workers</strong> com limite de CPU/RAM garantido</li>
        <li><strong>Stacks Compose &amp; Git CI/CD</strong> com build automatizado</li>
        <li><strong>SSL Automático</strong> para subdomínios e domínios próprios</li>
        <li><strong>SSH Gateway (:2022)</strong> com chaves públicas isoladas</li>
        <li><strong>Backups &amp; Métricas</strong> em tempo real no console</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>⚡ Mensageria, Storage &amp; Ferramentas</h3>
      <ul>
        <li><strong>Task:</strong> filas HTTP com rate-limit, agendamento e backoff exponencial</li>
        <li><strong>Pub/Sub:</strong> NATS + JetStream multi-tenant (TCP + Gateway HTTP)</li>
        <li><strong>SNS:</strong> notificações Fan-out 1→N com Filter Policy e HMAC</li>
        <li><strong>Object Storage S3:</strong> armazenamento compatível com AWS SigV4 e URLs pré-assinadas</li>
        <li><strong>15 Ferramentas Grátis:</strong> Monitor de Uptime, Gerador SSH, Cron, JWT e mais</li>
      </ul>
    </td>
  </tr>
</table>

---

## Arquitetura de Segurança

```text
Internet Pública ──▶ HTTPS / TLS ──▶ Proxy Reverso (Anti-SSRF + Rate Limit) ──▶ Container do Cliente
                                                                                      │
                       Rede Interna Docker Isolada (Acesso Externo = 403 Forbidden)   │
                       ├── http://task-http:4223    (Filas Task)                      │
                       ├── http://pubsub-http:4223  &  nats://pubsub:4222 (Pub/Sub)   │
                       ├── http://sns-http:4223     (SNS Fan-out)                     │
                       └── http://s3:3900           (Object Storage S3 — Isolado)     ◀─┘
```

---

<div align="center">

### Comece gratuitamente por 30 dias

[**Criar conta grátis**](https://host.hospeda.app) · [**Ler a Documentação**](https://host.hospeda.app/docs) · [**Testar Ferramentas Grátis**](https://host.hospeda.app/ferramentas) · [**Status da Plataforma**](https://host.hospeda.app/status)

<sub>Feito no Brasil 🇧🇷 por <strong>Hospeda App Soluções</strong></sub>

</div>
