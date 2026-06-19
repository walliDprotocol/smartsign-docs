# Validade Jurídica da Assinatura Digital em Portugal

> A assinatura digital tem validade jurídica plena em Portugal — mas cometer erros no arquivo pode destruir essa validade. O erro mais comum: imprimir o documento assinado digitalmente.

**Guia completo no blog:** [Validade Jurídica da Assinatura Digital](https://sign.wallid.io/blog/validade-juridica-assinatura-digital-portugal)
**Plataforma:** [sign.wallid.io](https://sign.wallid.io)

---

## Base legal

| Regulamento | O que estabelece |
|-------------|-----------------|
| **eIDAS Art. 25.º, n.º 2** | QES tem o mesmo efeito jurídico que a assinatura manuscrita |
| **Decreto-Lei n.º 12/2021** | Transpõe o eIDAS para o direito português |
| **Código Civil Art. 387.º, n.º 2** | Valor probatório da assinatura eletrónica simples apreciado caso a caso |

---

## O erro que invalida tudo: imprimir o documento

Quando se imprime um documento assinado digitalmente:

- O **certificado criptográfico** fica na cópia digital, não no papel
- O papel é uma reprodução do conteúdo, não o documento jurídico
- Não é possível verificar a integridade do conteúdo
- A assinatura manuscrita aposta no papel **não substitui** a assinatura digital

**Regra:** O PDF assinado digitalmente é sempre o original. Guardar em papel = destruir a validade.

---

## LTV Timestamps — validade de longo prazo

O certificado da CMD tem prazo de validade. Sem LTV, a assinatura pode tornar-se inverificável quando o certificado expira.

**Long-Term Validation (LTV):** carimbo de tempo certificado incorporado no PDF no momento da assinatura. Permite verificar a validade da assinatura décadas depois, independentemente do estado do certificado original.

O WallID Smart Sign incorpora LTV em todas as assinaturas — a validade não está dependente de renovação do certificado.

---

## Não-repudiação

Com assinatura qualificada (CMD):

- O signatário **não pode negar** ter assinado o documento
- A identidade é verificada pela AMA (Agência para a Modernização Administrativa)
- O hash criptográfico prova que o conteúdo não foi alterado após a assinatura
- O timestamp prova o momento exato da assinatura

Em litígio: o ónus da prova inverte-se — quem nega ter assinado tem de provar a falsificação.

---

## Exceções — o que ainda exige notário

| Documento | Situação |
|-----------|----------|
| Escritura de compra e venda de imóvel | ❌ Exige notário — DL 116/2008 |
| Testamento | ❌ Exige notário |
| Atos de registo predial | ❌ Exige notário |
| Atos notariais em geral | ❌ Exige notário |
| Contrato de arrendamento | ✅ Válido com QES |
| CPCV | ✅ Possível — sem STJ definitivo |
| Contratos de trabalho | ✅ Válido com QES |

---

## Auditoria e prova em tribunal

O WallID Smart Sign gera por cada documento assinado:

- Certificado qualificado emitido pela AMA
- Hash SHA-256 do conteúdo
- Timestamp LTV certificado
- Audit trail com IP, data/hora e identidade de cada signatário

Conjunto imutável — admissível como prova documental em tribunal português e em qualquer Estado-Membro da UE.

→ [Experimenta na plataforma](https://sign.wallid.io)
→ [Artigo completo no blog](https://sign.wallid.io/blog/validade-juridica-assinatura-digital-portugal)
