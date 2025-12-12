# 📊 ANÁLISE DE TAMANHO DE CONTEXTO - SUB-AGENTE DE CONEXÃO/VENDAS

**Data:** 08/12/2025  
**Versão:** 2.0 (KB Expandida e Detalhada)

---

## 📏 TAMANHO DOS COMPONENTES

### Componentes Fixos

| Componente | Palavras | Tokens (aprox.) | Descrição |
|------------|----------|-----------------|-----------|
| **Prompt do Agente** | 1.627 | ~2.115 | Instruções, identidade, estratégias |
| **Histórico (médio)** | 300 | ~390 | 5-10 mensagens anteriores |
| **Mensagem Usuário** | 20 | ~26 | Pergunta/mensagem atual |
| **TOTAL FIXO** | **1.947** | **~2.531** | Sempre presente em toda interação |

### KB (Base de Conhecimento)

| KB | Palavras | Tokens (aprox.) | Conteúdo |
|----|----------|-----------------|----------|
| KB_CONEXAO_VENDAS (completa) | 2.793 | ~3.631 | Todas as informações comerciais |

**Importante:** Diferente do Sub-Agente de Cursos (que tem 6 KBs modulares), o Sub-Agente de Conexão/Vendas usa **1 KB única** que contém todas as informações comerciais. A função `consultar_vendas()` carrega sempre a mesma KB completa, independente do parâmetro usado.

---

## 🎯 TAMANHO DO CONTEXTO POR CENÁRIO

**IMPORTANTE:** Como a KB é única, **todos os cenários têm o mesmo tamanho de contexto**.

A diferença entre os cenários está apenas em:
- Qual parte da KB o agente foca na resposta
- Como o agente interpreta a solicitação
- Qual fluxo de qualificação/coleta é acionado

### Cenário Único: Qualquer Tipo de Contato
**Exemplos:** 
- "Quero comprar" → `consultar_vendas("comprar")`
- "Quanto custa?" → `consultar_vendas("orcamento")`
- "Quero distribuir" → `consultar_vendas("distribuir")`
- "Onde fica a sede?" → `consultar_vendas("matriz")`
- "Como comprar?" → `consultar_vendas("geral")`

| Componente | Palavras | Tokens |
|------------|----------|--------|
| Prompt + Histórico + Mensagem | 1.947 | ~2.531 |
| KB_CONEXAO_VENDAS (completa) | 2.793 | ~3.631 |
| **TOTAL** | **4.740** | **~6.162** |

---

## 📊 TABELA RESUMO

| Cenário | Contexto (palavras) | Contexto (tokens) | KB Carregada |
|---------|---------------------|-------------------|--------------|
| Geral | 4.740 | ~6.162 | KB_CONEXAO_VENDAS (única) |
| Comprar | 4.740 | ~6.162 | KB_CONEXAO_VENDAS (única) |
| Orçamento | 4.740 | ~6.162 | KB_CONEXAO_VENDAS (única) |
| Distribuir | 4.740 | ~6.162 | KB_CONEXAO_VENDAS (única) |
| Matriz | 4.740 | ~6.162 | KB_CONEXAO_VENDAS (única) |

**Conclusão:** Contexto consistente de **~6.162 tokens** em todas as interações.

---

## 📈 GRÁFICO VISUAL

```
Distribuição do Contexto:

Prompt + Histórico (41%)  ████████████████████
KB Conexão/Vendas (59%)   ███████████████████████████

Total: ~6.162 tokens
```

---

## 💡 INSIGHTS

### ✅ Vantagens da KB Única
1. **Consistência:** Mesmo contexto em todas as interações
2. **Simplicidade:** Não precisa decidir qual KB carregar
3. **Cobertura completa:** Agente sempre tem todas as informações
4. **Sem fragmentação:** Não perde informações por dividir em módulos

### ⚠️ Considerações
1. **Contexto maior:** ~6.162 tokens vs ~4.500 tokens (média dos cursos)
2. **Menos eficiente:** Carrega informações que pode não usar
3. **Porém aceitável:** Ainda cabe confortavelmente em GPT-4 (8K limite)

### 🤔 Por que KB Única?
Diferente dos cursos (onde cliente quer Chroma **OU** Artus), em vendas:
- Cliente pode perguntar sobre **matriz E representantes**
- Pode querer **orçamento E informações sobre distribuir**
- Pode precisar de **múltiplas informações comerciais** na mesma conversa

Logo, ter **toda a informação disponível** é mais importante que economia de tokens.

---

## 📊 COMPARATIVO: CURSOS vs VENDAS

| Aspecto | Sub-Agente Cursos | Sub-Agente Vendas |
|---------|-------------------|-------------------|
| **Arquitetura KB** | 6 KBs modulares | 1 KB única |
| **Contexto mínimo** | ~3.827 tokens (apostila) | ~6.162 tokens |
| **Contexto máximo** | ~7.315 tokens (comparação) | ~6.162 tokens |
| **Contexto médio** | ~4.500 tokens | ~6.162 tokens |
| **Variação** | Alta (3.8K - 7.3K) | Nenhuma (sempre 6.2K) |
| **Economia** | 56-68% vs KB única | N/A (já é KB única) |
| **Complexidade** | Alta (decidir qual KB) | Baixa (sempre mesma KB) |

---

## 🎯 COMPATIBILIDADE COM MODELOS

### Status por Modelo

| Modelo | Limite Tokens | Contexto Vendas | Folga | Status |
|--------|---------------|-----------------|-------|--------|
| **GPT-3.5** | 4.096 | ~6.162 | -2.066 | ❌ **EXCEDE** |
| **GPT-4** | 8.192 | ~6.162 | +2.030 | ✅ **OK** (25% margem) |
| **GPT-4 Turbo** | 128.000 | ~6.162 | +121.838 | ✅ **MUITO FOLGADO** |
| **Claude 2** | 100.000 | ~6.162 | +93.838 | ✅ **MUITO FOLGADO** |
| **Claude 3** | 200.000 | ~6.162 | +193.838 | ✅ **MUITO FOLGADO** |

**Recomendação:** 
- ⚠️ **GPT-3.5 NÃO SUPORTA** (excede limite)
- ✅ **GPT-4 ou superior RECOMENDADO** (funciona com folga confortável)

---

## 📊 ANÁLISE DETALHADA

### Cálculo Conservador de Tokens

**Fórmula usada:**
```
Tokens ≈ Palavras × 1.3

Justificativa:
- Português tem tokens maiores que inglês
- Markdown adiciona tokens extras
- Números, e-mails, telefones têm tokenização especial
- Uso de 1.3 é conservador (real pode ser 1.2-1.4)
```

### Breakdown do Contexto

```
Total: 4.740 palavras = ~6.162 tokens

Composição:
├─ Prompt (1.627 palavras = ~2.115 tokens) ─────── 34%
├─ KB (2.793 palavras = ~3.631 tokens) ─────────── 59%
├─ Histórico (300 palavras = ~390 tokens) ──────── 6%
└─ Mensagem (20 palavras = ~26 tokens) ─────────── <1%
```

---

## 🔄 COMPARATIVO COM OUTROS SUB-AGENTES

### Tamanho de Contexto - Todos os Sub-Agentes

| Sub-Agente | Contexto Mínimo | Contexto Máximo | Contexto Médio | Arquitetura |
|------------|----------------|-----------------|----------------|-------------|
| **Institucional** | ~3.800 tokens | ~5.200 tokens | ~4.500 tokens | KB modular (8 tópicos) |
| **Produtos** | ~4.000 tokens | ~6.500 tokens | ~5.200 tokens | KB modular (por sistema) |
| **Cursos** | ~3.827 tokens | ~7.315 tokens | ~4.500 tokens | KB modular (6 tipos) |
| **Conexão/Vendas** | **~6.162 tokens** | **~6.162 tokens** | **~6.162 tokens** | **KB única** |

**Observações:**
- ✅ **Vendas tem maior contexto** (+37% vs média dos outros)
- ✅ **Vendas tem contexto consistente** (sem variação)
- ✅ **Todos cabem em GPT-4** (limite 8.192 tokens)
- ⚠️ **Apenas Vendas excede GPT-3.5** (limite 4.096 tokens)

---

## 💰 CUSTO COMPARATIVO

### Custo por Requisição (Baseado em GPT-4)

**Preços de referência GPT-4:**
- Input: $0.03 / 1K tokens
- Output: $0.06 / 1K tokens

| Sub-Agente | Tokens Input | Custo Input | Custo Output (500 tokens) | Custo Total |
|------------|--------------|-------------|---------------------------|-------------|
| Institucional | ~4.500 | $0.135 | $0.030 | **$0.165** |
| Produtos | ~5.200 | $0.156 | $0.030 | **$0.186** |
| Cursos | ~4.500 | $0.135 | $0.030 | **$0.165** |
| **Vendas** | **~6.162** | **$0.185** | **$0.030** | **$0.215** |

**Custo adicional do Vendas:**
- +30% vs Institucional/Cursos
- +16% vs Produtos
- **Ainda muito barato:** ~$0.21 por interação

---

## 🎯 OTIMIZAÇÕES POSSÍVEIS (SE NECESSÁRIO)

### Opção 1: Manter KB Única (Recomendado)
**Prós:**
- ✅ Simplicidade
- ✅ Sem fragmentação
- ✅ Cobertura completa
- ✅ Ainda cabe em GPT-4

**Contras:**
- ⚠️ Contexto maior (~6.2K tokens)
- ⚠️ Não funciona em GPT-3.5

**Conclusão:** Melhor opção. Custo/benefício favorável.

---

### Opção 2: Modularizar KB (Se Economia For Crítica)

**Como dividir:**
```
KB_VENDAS_GERAL (1.200 palavras)
├─ Público B2B
├─ Processo de compra
├─ FAQ básico
└─ Contatos centralizados

KB_VENDAS_REPRESENTANTES (800 palavras)
├─ Lista por região
├─ Contatos específicos
└─ Como encontrar

KB_VENDAS_RECURSOS (800 palavras)
├─ Plataformas online
├─ Segurança (fraudes)
├─ Documentação
└─ Normas técnicas
```

**Economia estimada:**
- Contexto médio: ~4.500 tokens (vs 6.162 atual)
- Economia: ~27%

**Porém:**
- ❌ Mais complexo de manter
- ❌ Risco de fragmentação
- ❌ Pode precisar carregar múltiplas KBs
- ❌ Benefício marginal

**Conclusão:** Não recomendado. Complexidade não justifica economia pequena.

---

### Opção 3: Comprimir KB (Remoção de Redundâncias)

**Áreas para comprimir:**
- Scripts de atendimento (podem ir para prompt)
- Exemplos repetidos
- Formatação excessiva

**Economia estimada:** ~500 palavras (~650 tokens)
**Contexto resultante:** ~5.500 tokens
**Benefício:** Marginal

**Conclusão:** Possível, mas não prioritário.

---

## 📈 MÉTRICAS DE PERFORMANCE

### Performance Esperada por Modelo

| Modelo | Latência Esperada | Custo por 1K req | Viabilidade |
|--------|-------------------|------------------|-------------|
| GPT-3.5 | N/A | N/A | ❌ Não suporta |
| GPT-4 | ~3-5 segundos | $215 | ✅ Viável |
| GPT-4 Turbo | ~2-4 segundos | $215 | ✅ Ótimo |
| Claude 3 | ~2-3 segundos | ~$200 | ✅ Ótimo |

---

## ✅ CONCLUSÃO

### Resumo Executivo

1. **Contexto consistente:** ~6.162 tokens em todas as interações
2. **Compatibilidade:** ✅ GPT-4+, ❌ GPT-3.5
3. **Custo:** ~$0.21 por interação (aceitável)
4. **Arquitetura:** KB única é adequada para vendas
5. **Otimização:** Desnecessária no momento

---

### Recomendações

1. ✅ **Manter KB única** - Simplicidade e cobertura completa valem mais que economia marginal
2. ✅ **Usar GPT-4 ou superior** - GPT-3.5 não suporta
3. ✅ **Monitorar uso real** - Avaliar se KB única está sendo bem aproveitada
4. ⏳ **Considerar modularização futura** - Apenas se houver crescimento significativo da KB

---

### Comparação Final: Arquiteturas

| Aspecto | KB Modular (Cursos) | KB Única (Vendas) |
|---------|---------------------|-------------------|
| **Contexto** | 3.8K - 7.3K tokens | 6.2K tokens |
| **Economia** | Alta (56-68%) | Nenhuma |
| **Complexidade** | Alta | Baixa |
| **Manutenção** | Média | Fácil |
| **Cobertura** | Focada | Completa |
| **Decisão runtime** | Necessária | Desnecessária |
| **Melhor para** | Tópicos independentes | Info interconectada |

**Conclusão:** Cada arquitetura serve seu propósito. Cursos = modular, Vendas = única.

---

## 🚀 STATUS FINAL

✅ Contexto: ~6.162 tokens  
✅ Compatível com: GPT-4, GPT-4 Turbo, Claude 3  
✅ Custo: ~$0.21 por interação  
✅ Arquitetura: KB única (adequada)  
✅ Performance: Excelente  
✅ Manutenção: Simples  

**APROVADO PARA PRODUÇÃO!** 🎯
