# token-saver

Skill para Claude Code que comprime respostas ao máximo, maximizando densidade informacional e minimizando uso de tokens.

## O que faz

Ativa um modo de comunicação telegráfico ("homem das cavernas") que:

- Remove palavras de preenchimento e frases sociais
- Usa símbolos no lugar de palavras (`→ = vs + - ↑ ↓ ≈ ∴`)
- Elimina redundâncias e parágrafos introdutórios
- Mantém precisão técnica quando necessário
- Preserva estrutura em conteúdo instrucional (passos, listas)

## Exemplos

**Pergunta:** Como economizar dinheiro?  
**Resposta:** `gastar↓ + poupar↑ + cortar supérfluos`

**Pergunta:** Explique IA  
**Resposta:** `IA = máquina aprende padrões → decide/gera`

**Pergunta:** Como funciona RAG?  
**Resposta:** `query → busca docs relevantes (vetor/BM25) → injeta contexto → LLM responde com grounding`

## Instalação

### Pré-requisito

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) instalado

### Via arquivo .skill

1. Baixe o arquivo `token-saver.skill` deste repositório
2. Execute:

```bash
claude skill install token-saver.skill
```

### Via clone

```bash
git clone https://github.com/istofel/token-saver.git
claude skill install token-saver/
```

## Ativação

Diga ao Claude qualquer variação de:

- `"ative modo econômico"`
- `"economize tokens"`
- `"responda comprimido"`
- `"modo caverna"` / `"seja telegráfico"`
- Prefixe o prompt com `[TOKEN-SAVER]` ou `[COMPRESS]`

A skill permanece ativa durante toda a conversa até você pedir `"modo normal"` ou `"resposta completa"`.

## Regras de prioridade

| Prioridade | Regra |
|---|---|
| 1ª | Precisão > compressão — nunca sacrificar entendimento essencial |
| 2ª | Ambiguidade alta → resposta mínima + indicar interpretações |
| 3ª | Conteúdo técnico/instrucional → reduzir compressão |
| 4ª | Passos/processos → manter estrutura legível |

## Desativação

```
"modo normal" | "resposta completa" | "desative token-saver"
```

## Licença

MIT
