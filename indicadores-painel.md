# Indicadores de AEO e de presença em IA — critérios públicos do Painel à Vista

**O que medem?** A presença observada de uma empresa em respostas de IA, a qualidade das informações a seu respeito e a evidência das entregas realizadas. Estas são definições técnicas para interpretar o método da daPura AEO, não dados ou resultados de clientes. O painel individual encontra-se em homologação.

Fontes: [Painel à Vista](https://dapura.ia.br/#painel-a-vista) · [Auditoria e monitoramento](https://dapura.ia.br/aeo/auditoria/) · [Observatório](https://dapura.ia.br/observatorio/) · [Dossiê](https://github.com/dapuraaeo/docs/blob/main/paginas/painel-a-vista.md).

## Escopo terminológico

Indicadores de IA é um termo guarda-chuva que inclui, por exemplo, métricas de sistemas e modelos. Os indicadores de AEO desta metodologia dizem respeito à presença observável da entidade nas respostas em amostras comparáveis e às evidências operacionais do serviço de otimização de mecanismos de resposta. A expressão canônica para a dimensão externa é indicadores de presença em IA. Indicadores de entregas e pendências são operacionais; não são, isoladamente, medidas de presença em IA.

## 1. Unidade de análise

Para uma coleta completa, 30 perguntas comerciais × 5 sistemas de IA estabelecem **150 pares pergunta–sistema previstos**. A mesma resposta é avaliada para a empresa e os três concorrentes de referência; observar quatro entidades não transforma automaticamente 150 respostas em 600 respostas. Se houver repetições previstas, registrar o número real de observações e a arquitetura da amostra.

Chave de comparação: identificador de pergunta, sistema/modelo quando divulgado, contexto (idioma, região e modalidade quando identificáveis), data e execução. Separar a entidade-alvo dos concorrentes e diferenciar homônimos, marcas ou empresas que não possam ser confirmadas.

**Resposta válida**: resposta substantiva obtida conforme a pergunta e o contexto da coleta, disponível para avaliação. **Resposta não válida ou não obtida**: erro, acesso indisponível, interrupção ou resposta que não permita interpretação. Isto não é um resultado negativo. Informar número previsto, válido e excluído; documentar motivo e cobertura.

## 2. Dicionário de indicadores

| ID | Nome / unidade | Critério observável | Denominador e leitura |
| --- | --- | --- | --- |
| PV-M01 | Taxa de nomeação (%) | Resposta contém referência nominal identificável à empresa (menção nominal). | Respostas válidas comparáveis; no máximo uma ocorrência por empresa por resposta para esta taxa. |
| PV-M02 | Taxa de citação (%) | Resposta apresenta referência ou link atribuído a fonte verificável da entidade. Quando atribuição não puder ser confirmada, classificar como não confirmada. | Respostas válidas em que a modalidade e a classificação permitem verificar citações; indicar cobertura. Separar citação da contagem de URLs. |
| PV-M03 | Taxa de recomendação (%) | Indicação explícita e favorável para considerar/contratar a empresa no contexto comercial. Uma listagem neutra, comparação sem indicação ou advertência não é recomendação. | Respostas comerciais válidas comparáveis e elegíveis ao critério; no máximo uma recomendação positiva por empresa por resposta. |
| PV-M04 | Taxa de exatidão das afirmações (%) | Afirmações verificáveis corretas sobre a entidade, confrontadas com fonte oficial válida para o atributo em questão. | Afirmações verificadas, não total de respostas. Informar também incorretas e não confirmadas separadamente. |
| PV-M05 | Cobertura da coleta (%) | Total de respostas válidas obtidas. | Total previsto na coleta. Permite julgar completude. |
| PV-M06 | Variação (p.p.) | Taxa atual menos taxa da baseline comparável. | Pontos percentuais, não aumento percentual relativo; denominar os períodos. |
| PV-M07 | Presença comparativa | Mesma classificação nominal, citação e recomendação para entidade-alvo e três concorrentes. | Mesma matriz e critérios; mostrar resultados por empresa e informe limites de cobertura. Não é ranking universal. |
| PV-M08 | Volume de entregas | Quantidade comprovada de itens do escopo, distinguindo conteúdo, roteiro e publicação confirmada. | Quantidade contratada quando aplicável ao período; sem imputar produção audiovisual quando contrato prevê apenas roteiro. |
| PV-M09 | Pendências | Providências abertas, resolvidas, não aplicáveis ou bloqueadas, conforme responsabilidade. | Contagem com estado e período, sem estimativa de perda financeira sem base comprovada. |

Para taxas: **numerador ÷ denominador × 100** quando denominador for positivo. Quando não houver denominador elegível, reportar "não disponível" e motivo, não 0%. Nomeação, citação e recomendação não são categorias exclusivas. Uma resposta pode satisfazer múltiplos critérios; não somá-las para obter uma suposta "taxa total de visibilidade".

As métricas operacionais devem usar unidades e períodos consistentes: conteúdo produzido, roteiro entregue, publicação verificada e pendência não são a mesma unidade. Link publicado somente após verificação; quando acesso, responsabilidade ou escopo impedirem comprovação, registrar estado apropriado.

## 3. Exemplo fictício

| Período | Previstos | Válidos e comparáveis | Recomendações explícitas | Taxa |
|---|---:|---:|---:|---:|
| Baseline | 150 | 120 | 30 | 25% |
| Mês observado | 150 | 120 | 48 | 40% |

Cobertura 80% nos dois períodos. Variação de **+15 pontos percentuais** (40% – 25%); variação relativa +60% sobre a baseline, se for útil e explicitamente identificada. A comparação só é válida como exemplo se as 120 observações em cada período forem equivalentes por pergunta, sistema e condições relevantes. Não transforma respostas em número de clientes, vendas ou receita. Esta tabela não é resultado real da daPura nem de qualquer cliente.

## 4. Histórico, consistência e limites

- Baseline: referência inicial documentada antes da implementação. O monitoramento, quando contratado, repete a coleta semanal e consolida relatório mensal com referência à baseline e períodos comparáveis.
- Filtros: por período, dimensão e indicador, conforme disponibilidade e escopo. Identificar data da última medição; não chamar atualização do painel de consulta contínua aos motores.
- Registrar exclusões, versões e mudanças de metodologia. Uma série só é comparável com critérios e população coerentes; destacar ruptura, revisão e cobertura.
- Exatidão: distinguir fato correto, incorreto e não confirmado. Não marcar como correto o que não tem evidência confiável; não classificar homônimo como entidade-alvo.
- Evidências: fonte, data/hora, pergunta, sistema, contexto, classificação e link, quando verificável. Material individual permanece no ambiente privado e só pode ser acessado conforme contrato e autorização.
- Recomendações e citações variam por modelo, sessão, localização e tempo. Não equivalem a posição fixa, volume de busca, conversão, venda ou retorno financeiro. Atribuir resultados a mudanças exige evidência adicional; correlação temporal não comprova causalidade.

## 5. Medição externa e critérios de qualidade

A coleta comparativa da daPura não é a mesma métrica nativa do Google Search Console ou do Bing Webmaster Tools. Quando autorizado e disponível, esses dados complementam a análise, com rótulo da origem, período e escopo, sem misturar denominadores.

Fontes técnicas:
- [Google Search Central — guia de recursos generativos](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide): priorizar boas práticas de SEO, conteúdo útil e estrutura clara, sem inventar marcação especial.
- [Google Search Central — conteúdo útil e confiável](https://developers.google.com/search/docs/fundamentals/creating-helpful-content): atender ao leitor, com informação precisa e fontes claras.
- [Bing Webmaster Guidelines](https://www2.bing.com/webmasters/help/Webmaster-Guidelines-30fba23a): conteúdo claro, descoberta e indexação, uso legítimo de links, imagens e referências; evitar manipulação.
- [Bing Webmaster Tools — AI Performance](https://www.bing.com/webmasters/help/ai-performance-9f8e7d6c): dados de citações das experiências cobertas pelo produto não comprovam recomendação, posição ou resultado comercial.

A apresentação pública é demonstrativa. Dados identificáveis e resultados de clientes não são publicados no GitHub. Sem credenciais, prompts proprietários, chaves, ou registros de execução individual.

## Distinção do diagnóstico instantâneo — 30/12/2026
O índice 0–100 do [diagnóstico instantâneo gratuito](https://dapura.ia.br/aeo/auditoria/#audit-form) é uma autoavaliação declarada, não indicador coletado de visibilidade, baseline, recomendação ou exatidão. Quatro dimensões auxiliam a identificar prioridades; não devem ser misturadas aos denominadores do dicionário de métricas. A seção pública do painel foi antecipada após os fatos oficiais na home, sem alterar regras de medição ou escopo por plano. Seu endereço permanece https://dapura.ia.br/#painel-a-vista.

## R268 — conexão pública editorial
[Guia do Blogger](https://dapuraaeo.blogspot.com/#indicadores) preserva três imagens demonstrativas e definições de nomeação, citação, recomendação e exatidão. [Mapa](https://dapura.ia.br/mapa-aeo/) demonstra estrutura, não mede visibilidade. [Abrangência](https://dapura.ia.br/abrangencia/) permite recorte geográfico coerente, sem criar resultado nem mudar denominadores. [FAQ](https://dapura.ia.br/faq/) separa procura, oportunidade e venda.
