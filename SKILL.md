---
name: conveyor-belt
description: Pipeline runner com isolamento de contexto. Carrega uma esteira (sequência de steps) definida em `skills-config/conveyors/<nome>.md` na raiz do projeto e executa cada step como subagent, do início ao fim, sem interromper o usuário. Cada step só conhece seu input/output — não vê o resto da esteira. Use SOMENTE quando o usuário invocar explicitamente com "/cb", "/conveyor-belt", "rodar esteira", "executar esteira", "conveyor", ou variações.
---

# conveyor-belt (/cb)

Executor de pipelines com **isolamento de contexto por step**. Cada passo da esteira roda como subagent — recebe input, devolve output. O contexto principal só conhece o nome dos steps e a ordem; nunca carrega as instruções/skills internas de steps que não vai executar.

## Invocação

```
/cb <nome-da-esteira>
```

Único argumento: o nome da esteira. Mapeia para `skills-config/conveyors/<nome-da-esteira>.md` (extensão implícita).

Qualquer informação adicional que o usuário precise passar (string, arquivo, contexto) vem da **conversa** — mensagem corrente, mensagens anteriores, arquivos abertos. Não há input posicional. Cabe ao Step 1 da esteira, via suas `instructions`, decidir o que extrair do contexto.

## Resolução da esteira

1. Tomar **CWD** (diretório de onde o comando foi chamado).
2. Procurar `<CWD>/skills-config/conveyors/<nome>.md`.
3. Se não achar, subir até 3 níveis tentando `<parent>/skills-config/conveyors/<nome>.md` (pra cobrir invocação de subpastas do monorepo).
4. Se ainda não achar, **falhar com mensagem clara**: nome do arquivo procurado, caminhos testados, e listar esteiras disponíveis (`ls skills-config/conveyors/*.md`).

Não inventar uma esteira. Não improvisar steps. Sem arquivo, sem execução.

## Formato de uma esteira

Arquivo `skills-config/conveyors/<nome>.md` segue este shape:

```markdown
---
name: <slug>
description: <o que essa esteira faz>
---

# <Título>

## Step 1 — <nome curto>
- subagent_type: <tipo do agent ou "general-purpose">
- skills: [skill-a, skill-b]   # opcional
- input: <descrição do que esse step recebe>
- output: <descrição do que esse step DEVE devolver>
- instructions: |
    <prompt completo do subagent — instruções, regras, formato de saída>

## Step 2 — ...
(mesma estrutura)
```

Campos por step:
- **subagent_type** (obrigatório): qual agent usar. `general-purpose` é o default seguro.
- **skills** (opcional): skills que o subagent pode invocar. Mencionar no prompt do subagent.
- **output** (opcional): formato esperado, documentação para quem desenha a esteira. Pode ser inferido das `instructions`.
- **instructions** (obrigatório): bloco YAML literal (`|`) com o prompt do subagent. Tudo que ele precisa saber pra fazer o trabalho — incluindo onde buscar o que precisa (conversa, arquivo, output do step anterior).

A esteira não tem "input" formal. Cada step recebe apenas suas `instructions`. Quando um step depende do anterior, o output do step anterior é anexado automaticamente como `--- previous step output ---` no fim do prompt; cabe às `instructions` dizerem se e como usar isso.

## Execução

Ao invocar:

1. **Carregar a esteira** (ver "Resolução"). Ler o arquivo. Identificar steps em ordem.
2. **Anunciar em uma linha**: `Esteira: <nome> · <N> steps`. Sem listar steps.
3. **Para cada step, em ordem**:
   - Chamar `Agent` tool com `subagent_type` declarado.
   - `prompt` do subagent = `instructions` do step, literal. Para o Step 1, nada mais é anexado. Para steps seguintes, anexar o output do step anterior no fim, no formato:
     ```
     --- previous step output ---
     <output>
     ```
   - Aguardar retorno. Capturar como `step_<N>_output`.
   - Anunciar em uma linha: `Step <N> ok.` (sem dump do output a menos que seja curto e útil).
4. **Ao fim**: entregar `step_<último>_output` ao usuário em formato apropriado.

## Regra de não-interrupção

**Default: tocar até o fim sem perguntar.** Se um step falhar ou devolver output ambíguo:

1. Tentar **uma vez** corrigir autonomamente (re-prompt do subagent com diagnóstico do que faltou).
2. Se ainda assim falhar, seguir pro próximo step apenas se o failure for não-bloqueante (step opcional).
3. Se for bloqueante, **só então** pausar e reportar ao usuário com: nome do step, o que faltou, o que foi tentado, o que ele precisa decidir.

**Casos graves que justificam pausa imediata** (não tentar autocorrigir):
- Operação destrutiva irreversível detectada (delete em produção, force push, drop table).
- Credencial/segredo ausente que impediria continuar.
- Ambiguidade que mudaria o resultado final substancialmente (escolha entre dois caminhos com efeitos opostos).
- Subagent reportando erro de segurança ou política.

Tudo o resto — output truncado, formato ligeiramente diferente, retry de rede, lint quebrando — é resolvido sem chamar o usuário.

## Restrições

- **Nunca executar trabalho de um step diretamente no contexto principal.** Sempre via `Agent`. O ponto da esteira é isolamento.
- **Não ler skills/instruções de steps que ainda não chegou a vez.** O main só precisa saber o nome, subagent_type e I/O. As instruções detalhadas vão direto pro subagent quando ele for chamado.
- **Não mesclar steps.** Se a esteira tem 3 steps, são 3 chamadas de `Agent`. Não otimizar "ah, junto 1 e 2".
- **Não criar a esteira em runtime.** Se o usuário pediu `/cb foo` e `foo.md` não existe, é erro — não tentar adivinhar steps.

## Output ao usuário

Durante execução: uma linha por step (`Step N ok.` ou `Step N falhou; tentando recuperar.`).
Ao fim: entregar o output final do último step. Se for caminho de arquivo, mencionar o caminho. Se for texto, entregar o texto. Sem resumo do que cada step fez — o usuário não pediu relatório.

Se pausou no meio por caso grave: relato curto do step travado e a decisão pendente.
