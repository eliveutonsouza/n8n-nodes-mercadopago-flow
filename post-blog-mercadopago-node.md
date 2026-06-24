# n8n-nodes-mercadopago-flow: Integre o Mercado Pago ao seu n8n sem escrever uma linha de código

Se você usa o n8n para automatizar processos e precisa lidar com pagamentos no Brasil, sabe o quanto pode ser trabalhoso integrar o Mercado Pago manualmente — chamadas de API, autenticação, tratamento de erros, webhooks... tudo isso antes mesmo de começar a montar o fluxo de negócio de verdade.

O `n8n-nodes-mercadopago-flow` resolve exatamente isso.

---

## O problema

O n8n é uma das ferramentas de automação mais poderosas que existem, mas não tem suporte nativo ao Mercado Pago. A solução convencional é usar o node HTTP Request e montar tudo na mão: headers de autenticação, estrutura de payload, parsing da resposta, tratamento de erros...

Para quem precisa de PIX, assinaturas recorrentes, gestão de clientes e webhooks ao mesmo tempo, isso vira rapidamente um pesadelo de manutenção.

---

## O que é o `n8n-nodes-mercadopago-flow`

É um node customizado para o n8n que encapsula **15 recursos da API do Mercado Pago** em uma interface visual, intuitiva e pronta para usar. Você seleciona o recurso, preenche os campos e conecta ao seu fluxo. Nada de JSON na mão, nada de autenticação manual.

Desenvolvido em TypeScript, open source (MIT), disponível no npm e compatível com n8n >= 2.0.3.

---

## O que ele suporta

| Recurso               | Operações disponíveis                                            |
| --------------------- | ---------------------------------------------------------------- |
| PIX                   | Criar, Consultar, Reembolsar                                     |
| Planos                | Criar, Consultar, Listar, Atualizar                              |
| Assinaturas           | Criar, Pausar, Retomar, Cancelar, Consultar, Listar              |
| Webhooks              | Registrar, Consultar, Listar, Excluir                            |
| Payments              | Criar, Consultar, Listar, Buscar, Reembolsar, Capturar, Cancelar |
| Customers             | Criar, Consultar, Atualizar, Deletar, Listar, Buscar             |
| Cards                 | Criar, Consultar, Deletar, Listar                                |
| Preferences           | Criar, Consultar, Atualizar                                      |
| QR Orders             | Criar, Consultar, Listar                                         |
| POS                   | Criar, Consultar, Atualizar, Deletar, Listar                     |
| Stores                | Criar, Consultar, Atualizar, Deletar, Listar                     |
| Chargebacks           | Consultar, Listar, Enviar Documentação                           |
| OAuth                 | Autorizar, Renovar Token, Obter Info do Usuário                  |
| Payment Methods       | Listar                                                           |
| Identification Types  | Listar                                                           |

O foco principal do projeto está em **PIX** e **Assinaturas**, que são os casos de uso mais comuns e os que têm mais nuances na API do Mercado Pago.

---

## Como funciona na prática

### Pagamento PIX

Você adiciona o node ao seu workflow, seleciona o recurso **PIX** e a operação **Criar**. Preenche valor, descrição e e-mail do pagador. O node retorna o QR Code e o código copia-e-cola — pronto para exibir pro usuário ou enviar por WhatsApp/e-mail.

```json
{
  "id": "123456789",
  "status": "pending",
  "amount": 49.90,
  "qrCode": "00020126...",
  "qrCodeBase64": "data:image/png;base64,...",
  "payerEmail": "cliente@exemplo.com"
}
```

### Assinaturas recorrentes

O fluxo de assinatura envolve uma etapa importante que vale destacar: o **token do cartão precisa ser gerado no frontend** usando o CardForm oficial do Mercado Pago. Isso é uma exigência da própria API — o Mercado Pago exige prova de consentimento do pagador, que só existe quando o cartão é digitado pelo usuário no navegador.

O fluxo recomendado é:

```
Frontend (CardForm MP) → Webhook no n8n → Node Assinaturas → API Mercado Pago
```

A documentação do projeto explica passo a passo como montar essa arquitetura mínima com uma página HTML simples.

---

## Requisitos importantes antes de começar

Dois pontos críticos que o README deixa bem claro:

**PIX só funciona com credenciais de produção.** O Mercado Pago não suporta PIX no ambiente sandbox. Você precisará de credenciais reais para testar.

**Assinaturas exigem conta Checkout Pro.** Se sua conta Mercado Pago não for do tipo Checkout Pro, a criação de assinaturas via API não vai funcionar — independente do node ou da implementação.

---

## Como instalar

### n8n Self-Hosted (recomendado)

```bash
npm install n8n-nodes-mercadopago-flow
docker restart n8n
```

Depois de reiniciar, o node aparece automaticamente na lista de nodes do n8n.

### n8n Cloud

No n8n Cloud, vá em **Settings → Community Nodes** e instale o pacote:

```
n8n-nodes-mercadopago-flow
```

### Configurando as credenciais

1. No painel do Mercado Pago, acesse [Developers → Credenciais](https://www.mercadopago.com.br/developers/panel/credentials)
2. Copie seu **Access Token**
3. No n8n, vá em **Credentials → Add Credential → Mercado Pago API**
4. Cole o Access Token e selecione o ambiente (Sandbox ou Production)

---

## Segurança

O node foi construído com algumas garantias importantes:

- Tokens nunca são logados
- Suporte a idempotência via `X-Idempotency-Key` (evita cobranças duplicadas)
- Validação de CPF/CNPJ e e-mails antes de enviar para a API
- Suporte completo a ambientes sandbox e produção

---

## Links

- **GitHub**: [github.com/eliveutonsouza/n8n-nodes-mercadopago-flow](https://github.com/eliveutonsouza/n8n-nodes-mercadopago-flow)
- **NPM**: [npmjs.com/package/n8n-nodes-mercadopago-flow](https://www.npmjs.com/package/n8n-nodes-mercadopago-flow)
- **Documentação de campos**: disponível no repositório em `docs/GUIA_CAMPOS.md`
- **Issues e sugestões**: [github.com/eliveutonsouza/n8n-nodes-mercadopago-flow/issues](https://github.com/eliveutonsouza/n8n-nodes-mercadopago-flow/issues)

Contribuições são bem-vindas. Se você usou o node e tem feedback, abre uma issue ou um PR.
