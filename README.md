# Monitoring — daPura AEO

Monitoramento público (método e modelos) de citações em assistentes de IA e medição de AEO da daPura. Aqui fica **como medir**; dados de clientes, prompts proprietários e resultados individuais não são publicados.

- Site: https://dapura.ia.br · Blog: https://dapura.ia.br/blog/ · Como medir: https://github.com/dapuraaeo/monitoring
- Organização: https://github.com/dapuraaeo
- Relacionados: [docs](https://github.com/dapuraaeo/docs) · [semantica](https://github.com/dapuraaeo/semantica) · [schema](https://github.com/dapuraaeo/schema) · [knowledge-graph](https://github.com/dapuraaeo/knowledge-graph) · [blog](https://github.com/dapuraaeo/blog)
- Pacote de expansão: `dapura-github-pacote-completo.zip` (197 arquivos) publicado em https://github.com/dapuraaeo/docs — planilhas/modelos individuais devem ser descompactados a partir dele.

## O que monitorar

- **Menção:** a empresa aparece pelo nome identificável? **Citação:** fonte/URL atribuída? **Recomendação:** indicação explícita de contratação? Registrar separadamente.
- **Posição e contexto:** citada como recomendação, exemplo ou apenas listada? Ao lado de quais concorrentes?
- **Exatidão:** nome, serviços, cidade e contato batem com a entidade declarada (repositório semantica)?
- **Consistência:** as mesmas informações em ChatGPT, Gemini, Perplexity, Copilot e AI Overviews?

## Método

1. **Perguntas fixas** por intenção (categoria, problema, comparação, local) — mesmas perguntas a cada ciclo, para comparar.
2. **Registro datado** de cada resposta: assistente, pergunta, data, citada ou não, trecho e fontes citadas.
3. **Comparação ao longo do tempo:** taxa de citação, exatidão e presença de concorrentes, antes/depois de cada mudança (identidade, estrutura, conteúdo).
4. **Correção na fonte:** divergência se corrige no site, schema e perfis — não se “otimiza” a resposta diretamente.

## Limites honestos

- Respostas de IA variam por sessão, região e modelo: medição é tendência, não garantia de citação.
- Sem contas falsas, sem avaliações inventadas e sem violar regras das plataformas.
- Sem segredos, chaves de API, credenciais ou dados de clientes neste repositório.

## Observatório daPura
O [Observatório público](https://dapura.ia.br/observatorio/) apresenta a metodologia 30 perguntas × 5 IAs × 3 concorrentes, sem série medida publicada na captura de 28/12/2026. Medir separadamente menção, citação e recomendação; distinguir respostas válidas de ocorrências por concorrente. [16 pilares](https://github.com/dapuraaeo/blog/blob/main/pilares/README.md) são dimensões editoriais, não evidência de visibilidade.

## Painel à Vista — indicadores explicados
[Dicionário com critérios, denominadores e exemplos fictícios](indicadores-painel.md) · [Dicionário legível por máquina](indicadores-painel.json) · [Dossiê orientado a gestores](https://github.com/dapuraaeo/docs/blob/main/paginas/painel-a-vista.md). Não confundir a indicação por IA com mera nomeação, nem com faturamento ou visitas. Interface individual em homologação; nenhum dado real publicado.

## Arquitetura R215 e indicadores

[Arquitetura semântica oficial](https://dapura.ia.br/aeo/entidade-e-wikidata/#arquitetura-semantica): 3 níveis, 16 eixos, 8 grafos, 51 relações tipadas, 172 registros conceituais e 81 QIDs distintos registrados; vínculo editorial não equivale à identidade Wikidata. [Catálogo de referências](https://dapura.ia.br/aeo/entidade-e-wikidata/#catalogo-81).

[Biblioteca temática](https://dapura.ia.br/blog/): 16 grupos (pilares), 41 subgrupos com âncoras próprias e 1.000 temas/lemas planejados, não artigos publicados. O [mapa único de subgrupos e exemplos de intenção](https://github.com/dapuraaeo/blog/blob/main/pilares/subgrupos.csv) organiza consultas de clientes como hipóteses editoriais, não volumes medidos.

A presença de termos no catálogo e a publicação do painel não provam integração operacional, observação de respostas ou medição efetiva. Preserve a definição original e denominadores dos indicadores.
