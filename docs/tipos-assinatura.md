# Tipos de Assinatura Eletrónica em Portugal: QES, AES e SES

> Os 3 níveis de assinatura eletrónica têm força jurídica diferente. Escolher o nível errado pode invalidar o contrato ou criar overengineering desnecessário.

**Guia completo no blog:** [Tipos de Assinatura Eletrónica](https://sign.wallid.io/blog/tipos-assinatura-eletronica-qualificada-avancada-simples)
**Plataforma:** [sign.wallid.io](https://sign.wallid.io)

---

## Os 3 tipos ao abrigo do Regulamento eIDAS

### 1. Assinatura Eletrónica Qualificada (QES)

O nível máximo. Equivale à assinatura manuscrita por lei — sem necessidade de prova adicional em tribunal.

**Como:** Chave Móvel Digital (CMD) ou Cartão de Cidadão  
**Base legal:** eIDAS Art. 25.º, n.º 2 — presunção automática de equivalência  
**Usar quando:** Contratos de trabalho, arrendamento, CPCV, documentos com impacto jurídico relevante

### 2. Assinatura Eletrónica Avançada (AES)

Valor probatório sólido. Não tem presunção automática, mas é forte em tribunal com certificado válido.

**Como:** Certificado de entidade certificadora não-qualificada  
**Base legal:** eIDAS Art. 26.º — requisitos de integridade e identificação  
**Usar quando:** Contratos B2B internos, aprovações internas, documentos de gestão

### 3. Assinatura Eletrónica Simples (SES) + eSeal

Nível base. Cobre 80% dos casos operacionais do dia a dia.

**Como:** Email confirmado + eSeal da plataforma + hash + timestamp  
**Base legal:** eIDAS Art. 3.º — admitido como prova, apreciado caso a caso  
**Usar quando:** Confirmações, ordens internas, documentos de baixo risco

---

## Comparação rápida

| | QES | AES | SES + eSeal |
|--|-----|-----|-------------|
| Equivalência manuscrita | ✅ Automática | ❌ | ❌ |
| Valor em tribunal | Máximo | Sólido | Variável |
| Meio de identificação | CMD / CC | Certificado | Email |
| Custo/complexidade | Maior | Médio | Baixo |
| Cobre casos diários | ✅ | ✅ | ✅ 80% |

---

## Como escolher

```
Documento com impacto legal crítico?
  → Sim: usa QES (CMD)
  → Não: é contrato B2B ou interno?
      → Sim: AES é suficiente
      → Não: SES + eSeal resolve
```

---

## WallID Smart Sign suporta os 3 níveis

Configuras o nível por envelope — o mesmo fluxo de plataforma independentemente do nível escolhido.

→ [Experimenta na plataforma](https://sign.wallid.io)
→ [Artigo completo no blog](https://sign.wallid.io/blog/tipos-assinatura-eletronica-qualificada-avancada-simples)
