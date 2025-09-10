# 🧩 API & Webhooks — EasyData

> Integre o EasyData aos seus sistemas com **APIs REST** e **Webhooks** seguros e escaláveis.  
> Aqui você encontra **links oficiais**, **conceitos**, **padrões** e **exemplos práticos** para começar rápido.

---

## 🔗 Endpoints oficiais (produção)

| Área | Backend (API) | Documentação Pública |
|---|---|---|
| **Integração (API principal)** | [api.easydata.info](https://api.easydata.info) | [wiki.api.easydata.info](https://wiki.api.easydata.info) |
| **Arquivos** | [api.files.easydata.info](https://api.files.easydata.info) | [wiki.api.files.easydata.info](https://wiki.api.files.easydata.info) |
| **Licenças** | [api.licenca.easydata.info](https://api.licenca.easydata.info) | [wiki.api.licenca.easydata.info](https://wiki.api.licenca.easydata.info) |

> **Dica:** guarde estes links na sua *toolbox* de integração. Rotas, limites e exemplos detalhados estão nas documentações específicas.

---

## 🔐 Autenticação

- **Bearer Token** via cabeçalho `Authorization`.
- **TLS (HTTPS)** obrigatório.
- Tokens/escopos são gerenciados no **painel do cliente** (onboarding).

```http
GET /v1/pedidos?status=aberto HTTP/1.1
Host: api.easydata.info
Authorization: Bearer SEU_TOKEN_AQUI
Accept: application/json
```

---

## 📦 Padrões da API

- **Formato:** JSON (UTF-8).  
- **Paginação:** normalmente `page` e `limit` (ver docs de cada serviço).  
- **Idempotência (recomendado):** em POST/PUT sensíveis, envie `Idempotency-Key: <uuid>`.  
- **Timezones:** timestamps em **UTC** (ISO-8601), salvo indicação contrária.

```bash
curl -X GET "https://api.easydata.info/v1/pedidos?page=1&limit=50&status=aberto"   -H "Authorization: Bearer SEU_TOKEN_AQUI"   -H "Accept: application/json"
```

---

## 🔁 Webhooks

Receba eventos em tempo real (ex.: `pedido_atualizado`, `nota_fiscal_emitida`, `baixa_receber`).

### 1) Cadastro do endpoint
- Informe uma **URL pública** (HTTPS) que receba `POST` com `Content-Type: application/json`.
- Selecione os **eventos** desejados nas preferências (ver docs).

### 2) Segurança e assinatura
- Cada entrega inclui **assinatura HMAC** nos cabeçalhos — **valide sempre** antes de processar.

**Cabeçalhos (exemplo):**
```
X-ED-Event: nota_fiscal_emitida
X-ED-Delivery: 0a7b3c1d-...-e92f
X-ED-Timestamp: 2025-09-10T12:34:56Z
X-ED-Signature: sha256=HEX_ASSINATURA
```

**Cálculo (ilustrativo):** `HMAC_SHA256(secret, X-ED-Timestamp + '.' + body)`

**Node.js:**
```js
import crypto from "node:crypto";

export function isValidSignature({ secret, timestamp, body, signature }) {
  const payload = `${timestamp}.${body}`;
  const digest = crypto.createHmac("sha256", secret).update(payload).digest("hex");
  return `sha256=${digest}` === signature;
}
```

**C# (.NET):**
```csharp
using System.Security.Cryptography;
using System.Text;

bool IsValidSignature(string secret, string timestamp, string body, string signatureHeader) {
    var payload = $"{timestamp}.{body}";
    using var hmac = new HMACSHA256(Encoding.UTF8.GetBytes(secret));
    var hash = hmac.ComputeHash(Encoding.UTF8.GetBytes(payload));
    var hex = BitConverter.ToString(hash).Replace("-", "").ToLowerInvariant();
    return $"sha256={hex}" == signatureHeader;
}
```

### 3) Retentativas
- Responda **200** após validar e enfileirar.
- Em falha, o EasyData **reencaminha** com *backoff*. Garanta **idempotência** do seu lado (use `X-ED-Delivery`).

### 4) Exemplo de payload (simplificado)
```json
{
  "id": "nf-12345",
  "evento": "nota_fiscal_emitida",
  "emitida_em": "2025-08-25T13:45:10Z",
  "pedido_id": "pd-987",
  "chave_acesso": "NFe3515...XYZ",
  "valor_total": 1299.90
}
```

---

## 🧪 Fluxo (Mermaid)

```mermaid
sequenceDiagram
  participant S as Seu Sistema
  participant E as EasyData API
  participant W as Seu Webhook

  S->>E: GET /v1/pedidos (Bearer Token)
  E-->>S: 200 OK (JSON)

  E-->>W: POST /webhook (evento + X-ED-Signature)
  W-->>E: 200 OK (processamento assíncrono)
```

---

## ⚠️ Tratamento de erros

| HTTP | Significado | Ação sugerida |
|---:|---|---|
| 400 | Requisição inválida | Revise parâmetros/corpo |
| 401 | Não autenticado | Verifique token/escopo |
| 403 | Proibido | Cheque permissões |
| 404 | Não encontrado | Valide IDs e rotas |
| 409 | Conflito | Use **Idempotency-Key** / reenvio seguro |
| 429 | Muitos pedidos | Aplique *retry* com backoff |
| 500+ | Erro no servidor | Tente novamente e registre evidências |

---

## ✅ Checklist de produção

- [ ] HTTPS válido e horário do servidor **sincronizado** (NTP).  
- [ ] **Rotas e escopos** conferidos nas docs.  
- [ ] **Logs/alertas** para falhas de webhook (4xx/5xx).  
- [ ] **Idempotência** em criação/baixa.  
- [ ] Rotina de **rotação de tokens/secrets**.

---

## 📚 Documentações específicas

- **Integração (API principal)**  
  - Backend: [https://api.easydata.info](https://api.easydata.info)  
  - Docs: [https://wiki.api.easydata.info](https://wiki.api.easydata.info)

- **Arquivos**  
  - Backend: [https://api.files.easydata.info](https://api.files.easydata.info)  
  - Docs: [https://wiki.api.files.easydata.info](https://wiki.api.files.easydata.info)

- **Licenças**  
  - Backend: [https://api.licenca.easydata.info](https://api.licenca.easydata.info)  
  - Docs: [https://wiki.api.licenca.easydata.info](https://wiki.api.licenca.easydata.info)

---

## 🤝 Suporte

- 📱 WhatsApp: **(83) 3502-1103** — [Clique para conversar](https://wa.me/558335021103)  
- ☎️ Telefone: **(83) 3044-3993**  
- 📧 E-mail: **contato@easydatasolutions.com.br**

<p align="center">Feito com 💙 pela equipe EasyData</p>
