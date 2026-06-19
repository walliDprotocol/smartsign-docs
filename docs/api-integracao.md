# API de Assinatura Digital em Portugal — Integração REST

> Como integrar assinatura digital qualificada com CMD via REST API. Automatiza contratos de trabalho, onboarding, faturas e qualquer documento com fluxo multi-parte — sem intervenção manual.

**Guia completo no blog:** [API de Assinatura Digital](https://sign.wallid.io/blog/api-assinatura-digital-portugal-automatizar-documentos)
**Plataforma:** [sign.wallid.io](https://sign.wallid.io)

---

## Por que integrar via API

| | Processo manual | Integração via API |
|--|----------------|--------------------|
| Volume | Limitado pela capacidade humana | Ilimitado |
| Velocidade | Depende de ação manual | Imediato após evento no sistema |
| Rastreabilidade | Manual, sujeita a erros | Log automático por envelope |
| Integração HRIS/ERP | Nenhuma | Nativa |
| Escalabilidade | Linear com headcount | Independente de pessoas |

---

## Casos de uso principais

### Recursos Humanos — Contratos de trabalho

Fluxo automatizado:
1. Novo colaborador criado no HRIS
2. Sistema chama a API e cria o envelope com o contrato
3. Colaborador recebe email com link de assinatura
4. Assina com CMD em qualquer dispositivo
5. Contrato assinado com QES devolvido automaticamente ao HRIS

Sem intervenção de RH no processo de assinatura.

### Jurídico — Procurações e contratos multi-parte

- Ordem de assinatura configurável: primeiro o cliente, depois o advogado com SCAP
- Notificação automática a cada signatário quando a vez é sua
- Webhook dispara quando todos assinaram — sistema jurídico é notificado imediatamente

### Financeiro — Ordens de compra e aprovações

- Aprovação com assinatura qualificada em vez de email sem valor probatório
- Audit trail por documento — quem aprovou, quando, com que identidade verificada
- Integração com sistemas de procurement e ERP

---

## Conceitos da API

### Envelopes

Unidade central da API. Um envelope contém:
- Um ou mais documentos
- Lista de signatários com ordem definida
- Configuração do nível de assinatura (QES, AES, SES)
- Configurações de notificação

### Signatários

Cada signatário tem:
- Email para notificação
- Posição no fluxo (sequencial ou paralela)
- Localização da assinatura no documento (coordenadas ou marcador)
- Nível de autenticação exigido (CMD, eSeal, etc.)

### Webhooks

A API notifica o sistema integrado via POST para o endpoint configurado quando:
- Signatário abre o link de assinatura
- Signatário completa a assinatura
- Todos os signatários assinaram (envelope completo)
- Signatário recusa ou expira o prazo

Sem polling — o sistema é notificado em tempo real.

---

## Segurança e conformidade

- Autenticação CMD gerida pela AMA — WallID não tem acesso ao PIN
- Dados em trânsito: TLS 1.3
- Documentos em repouso: cifrados
- Certificados qualificados emitidos por entidade certificadora acreditada
- Conformidade RGPD — dados processados em infraestrutura certificada

> **Nota:** Este guia não expõe endpoints, credenciais ou tokens reais. Para acesso à API e documentação técnica completa: [sign.wallid.io](https://sign.wallid.io)

---

## Validade jurídica das assinaturas via API

Assinaturas geradas via API têm a mesma validade que as geradas manualmente pela plataforma:
- Certificado qualificado emitido pela AMA
- LTV timestamp incorporado
- Hash SHA-256 do conteúdo
- Audit trail completo por envelope

eIDAS Art. 25.º — válido em toda a UE.

→ [Experimenta na plataforma](https://sign.wallid.io)
→ [Artigo completo no blog](https://sign.wallid.io/blog/api-assinatura-digital-portugal-automatizar-documentos)
