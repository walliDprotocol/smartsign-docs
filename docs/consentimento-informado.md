# Consentimento Informado Digital para Clínicas e Hospitais

> Como a digitalização dos consentimentos informados reduz custos, elimina papel e reforça a proteção jurídica em caso de litígio — ao abrigo da lei portuguesa e do Regulamento eIDAS.

**Guia completo no blog:** [Consentimento Informado Digital](https://sign.wallid.io/blog/consentimento-informado-digital-clinicas-hospitais)
**Plataforma:** [sign.wallid.io](https://sign.wallid.io)

---

## Obrigação legal — DGS Norma 015/2013

A **DGS Norma 015/2013**, combinada com a **Lei n.º 15/2014**, obriga consentimento informado escrito para mais de 30 procedimentos clínicos, incluindo:

- Cirurgias e intervenções sob anestesia geral ou loco-regional
- Endoscopias e broncoscopias
- Biópsias e punções
- Procedimentos com risco significativo de complicação
- Tratamentos de quimioterapia e radioterapia
- Procedimentos de reprodução medicamente assistida

O consentimento tem de ser **escrito, datado e assinado pelo utente** — um consentimento verbal não cumpre a norma para estes procedimentos.

---

## O custo real do papel

| Indicador | Estimativa |
|-----------|-----------|
| Custo impressão por consentimento | €0,05–0,15 |
| Arquivo físico (espaço, pastas, manuseio) | €500–1.500/ano |
| Pesquisa manual em caso de litígio | 2–4h por processo |
| Custo total estimado (50 procedimentos/dia) | €1.500–€5.000/ano |

Além do custo direto: documentos perdidos, ilegíveis ou não localizáveis criam exposição jurídica.

---

## Proteção jurídica em litígio

Com consentimento digital:

- **Hash SHA-256** prova que o conteúdo não foi alterado após assinatura
- **LTV Timestamp** prova o momento exato da assinatura
- **Identidade verificada** pela AMA via CMD — impossível de repudiar
- **Audit trail completo** — IP, dispositivo, data/hora, signatário

Em tribunal: a clínica apresenta o PDF assinado + relatório de audit trail. O utente não pode negar ter assinado nem alegar que o conteúdo foi alterado.

Com papel: a clínica tem uma folha que pode ser contestada quanto a autenticidade, data e conteúdo.

---

## RGPD Art. 9 — Dados de saúde

Os consentimentos informados contêm **dados de saúde**, que o RGPD classifica como **categoria especial** (Art. 9.º) — exigindo medidas técnicas adequadas.

Armazenar estes dados em papel não cumpre as exigências de segurança. O WallID Smart Sign:
- Cifra os documentos em repouso
- Restringe acesso por autenticação
- Mantém log de todos os acessos
- Permite eliminação e portabilidade conforme RGPD

---

## Fluxo de implementação

### Tablet na receção

1. Utente chega à receção para o procedimento
2. Funcionário seleciona o template de consentimento no tablet
3. Utente lê o consentimento no ecrã
4. Assina com **CMD** (QES) ou com **eSeal** (SES para contextos de menor risco)
5. Consentimento arquivado automaticamente — associado ao processo clínico

**Tempo total:** menos de 60 segundos. Sem papel. Sem impressora.

### Pré-consulta remota

Para procedimentos agendados com antecedência:
1. Sistema envia link de consentimento por email ao utente
2. Utente assina em casa antes da consulta
3. Clínica recebe webhook de confirmação de assinatura
4. Na data do procedimento, o consentimento está já arquivado

---

## Conformidade legal

| Regulamento | Cumprimento |
|-------------|-------------|
| DGS Norma 015/2013 + Lei 15/2014 | ✅ Consentimento escrito e assinado |
| RGPD Art. 9 — dados de saúde | ✅ Cifrado + acesso controlado |
| eIDAS Art. 25.º | ✅ QES equivale à assinatura manuscrita |
| Código Civil — valor probatório | ✅ Audit trail + hash + timestamp |

→ [Experimenta na plataforma](https://sign.wallid.io)
→ [Artigo completo no blog](https://sign.wallid.io/blog/consentimento-informado-digital-clinicas-hospitais)
