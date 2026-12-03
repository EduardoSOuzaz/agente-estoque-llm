# Agente de LLM para consulta de estoque (ReAct com Hugging Face)

Atividade semanal (Sala e Laboratório da Semana #10) — **Tópico: LLM Agents**

## Integrantes do grupo
- Eduardo de Souza de Oliveira (RA 816084-3)
- Giovanna Lanzi Lopes Torres (RA 809595-9)
- Isabella Castilho Palma (RA 816508-3)
- Mauricio Augusto Vieira de Nóbrega (RA 812505-1)

## Problema
Um LLM sozinho não tem acesso aos dados de estoque da empresa, erra contas ou inventa números.
Para a pergunta "quantos dias de estoque restam do parafuso M8 se eu comprar mais 500 unidades?",
o modelo sem ferramentas apenas pede mais informações.

## Solução
Um agente que segue o ciclo ReAct (pensar, agir, observar, responder). O modelo
`Qwen/Qwen2.5-3B-Instruct` (via `transformers`) decide qual ferramenta chamar e responde em JSON:

- `consultar_estoque`: devolve quantidade e consumo diário (dados fictícios);
- `calculadora`: avalia expressões aritméticas com `ast`, sem `eval`.

O código ainda aplica verificações: cobertura dos itens citados, tipo de resposta (unidades ou dias),
conferência dos números com a calculadora e cálculo só com números já conhecidos.

## Resultado
No teste principal, o agente consultou o estoque, a calculadora recusou um número inventado (1700)
e o agente refez a conta: (1200 + 500) ÷ 150 = **11,33 dias**. Os 5 testes extras também deram o resultado esperado.

## Arquivos
- `agente_estoque_llm.ipynb`: código e saídas executadas (Google Colab, GPU T4)
- `slides_agente_estoque.pdf`: apresentação de slides

## Como executar
Abra o notebook no Google Colab, ative a GPU (Ambiente de execução > Alterar tipo de ambiente de execução > T4) e execute as células em ordem.

## Referências
- JI, Ziwei et al. Survey of hallucination in natural language generation. *ACM Computing Surveys*, v. 55, n. 12, art. 248, 2023. Disponível em: https://arxiv.org/abs/2202.03629.
- YAO, Shunyu et al. ReAct: synergizing reasoning and acting in language models. *arXiv*, 2022. Disponível em: https://arxiv.org/abs/2210.03629.
- QWEN TEAM. Qwen2.5 technical report. *arXiv*, 2024. Disponível em: https://arxiv.org/abs/2412.15115.
- HUGGING FACE. Plataforma de modelos, datasets e aplicações de IA. Disponível em: https://huggingface.co/.
- HUGGING FACE. Qwen2.5-3B-Instruct (modelo). Disponível em: https://huggingface.co/Qwen/Qwen2.5-3B-Instruct.
- HUGGING FACE. Documentação da biblioteca Transformers. Disponível em: https://huggingface.co/docs/transformers.
- Assistente de IA (Claude, Anthropic) usado como apoio na construção do código e dos slides.
