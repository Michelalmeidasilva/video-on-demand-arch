## CHAPTER 2: 2 SISTEMATIZAÇÃO E AVALIAÇÃO QUALITATIVA DA LITERATURA SOBRE ARQUITETURAS DE STREAMING

Para o mapeamento do estado da arte, adotou-se o método de RSL. A Revisão Sistemática da Literatura (RSL) é definida como um meio de identificar, avaliar e interpretar toda a pesquisa disponível relevante para uma questão de pesquisa particular, área temática ou fenômeno de interesse Kitchenham (2012). Diferente de revisões tradicionais, a RSL segue uma metodologia rigorosa e um protocolo predefinido para garantir uma síntese justa e replicável das evidências. Este processo é fundamental para estabelecer o estado da arte e identificar lacunas no conhecimento atual sobre arquiteturas de streaming , protocolos e métricas de avaliação.

Para o gerenciamento das referências bibliográficas, utilizou-se a ferramenta JabRef. Este software open-source , baseado no formato BibTeX, permitiu a organização sistemática dos artigos, incluindo metadados essenciais como título, autores, ano de publicação e resumo. A ferramenta facilitou a classificação dos estudos, a detecção de duplicatas e a exportação das referências no formato BibTeX, garantindo a integridade e a padronização da base de dados da revisão.

Figura 1 - Fluxograma de RSL

![Image](/Users/user/workspace-personal/video-on-demand-arch/tcc/book/images/image_000000_c0a6c6484047e97468379c7b65f206d1729a5dade9a0efa1e3866c7e808b46e0.png)

Fonte: Elaborado pelo autor.

O processo foi fundamentado no guia prático para a área de Ciência da Computação desenvolvido por Neiva e Silva (2016), que detalha em passos objetivos as diretrizes originalmente propostas pela pesquisadora Bárbara Kitchenham. A execução de uma RSL bem-sucedida depende da criação de um protocolo de revisão, um documento que detalha previamente todos os passos a serem seguidos, garantindo a transparência e a mitigação de vieses do pesquisador. O fluxo de trabalho seguido foi dividido nas seguintes etapas:

## 2.1 Etapa 1: Planejamento e Estratégia de Busca

Esta etapa foi fundamental para o sucesso da revisão, pois definiu o protocolo de pesquisa que guiou todo o processo. Um planejamento estruturado assegurou a reprodutibilidade e a validade dos resultados. O foco residiu na definição precisa do escopo e na elaboração de uma estratégia de busca abrangente. As etapas incluíram:

- Definição das Questões de Pesquisa (QPs): A formulação das Questões de Pesquisa é o ponto de partida da RSL. Elas delimitam o escopo da investigação e orientam a extração das palavras-chave e a definição dos critérios de seleção. As perguntas foram elaboradas para cobrir os aspectos técnicos e metodológicos das arquiteturas de streaming .

As seguintes QPs foram definidas para nortear o estudo:

- QP1: Quais são as arquiteturas, protocolos e codecs predominantes no estado da arte de sistemas de streaming de vídeo?
- QP2: Quais métricas e metodologias são utilizadas para avaliar o desempenho e a QoE nessas arquiteturas?
- QP3: Quais ferramentas e tecnologias open-source estão disponíveis para a implementação e experimentação de arquiteturas de streaming ?

Ressalta-se que, embora os critérios gerais tenham sido definidos a priori, critérios específicos de avaliação da qualidade foram refinados após a leitura preliminar dos títulos e resumos, permitindo uma filtragem mais alinhada com a realidade da literatura encontrada.

- Definição das Palavras-Chave: Com base nas questões, realizou-se a extração de termos e sinônimos. Este processo envolveu identificar os conceitos centrais em

- cada questão e buscar variações, acrônimos e termos alternativos na literatura para garantir que a busca fosse abrangente e não omitisse estudos relevantes.
- Definição da String de Busca: As palavras-chave foram combinadas de forma estruturada utilizando operadores booleanos. Tipicamente, o operador 'OR' foi usado para agrupar sinônimos e termos alternativos, enquanto o operador 'AND' foi usado para conectar os diferentes blocos de conceitos, garantindo que os resultados contivessem todos os aspectos de interesse da pesquisa.
- Definição das Bases de Busca: A seleção de bases de dados acadêmicas foi criteriosa e justificada, priorizando aquelas de maior relevância para a área de Ciência da Computação, como IEEE Xplore, ACM Digital Library, Scopus, e Web of Science. A inclusão de múltiplas bases aumentou a cobertura da busca e a robustez da revisão.
- Definição dos Critérios de Inclusão e Exclusão: Critérios objetivos, derivados diretamente das questões de pesquisa, foram definidos para decidir quais artigos seriam selecionados. Estes critérios incluíram restrições como período de publicação, idioma, ou a exclusão de tipos de estudo específicos (e.g., revisões secundárias) para evitar a sobreposição de dados. Os critérios de inclusão definidos foram: (i) artigos publicados nos últimos 3 anos (2022-2025); (ii) escritos em língua inglesa ou portuguesa; (iii) disponíveis na íntegra; e (iv) que abordassem diretamente as questões de pesquisa.

## 2.2 Etapa 2: Execução e Refinamento da Busca

Esta etapa consistiu na aplicação prática da estratégia de busca definida no protocolo. O processo foi iterativo e incremental, permitindo o refinamento da string de busca e dos critérios de seleção à medida que os resultados preliminares eram analisados. Oobjetivo foi calibrar a sensibilidade e a precisão da busca para maximizar a recuperação de estudos relevantes. O processo resultante consistiu em seis iterações, com as seguintes características e resultados:

- Iteração 1: Busca Ampla Na primeira iteração, construiu-se uma string de busca abrangente, incorporando termos relacionados a todos os eixos centrais da pesquisa: streaming , codecs , protocolos, QoE, arquitetura e CDNs. A intenção inicial foi capturar o maior espectro possível de trabalhos.

```
String 1: ("Video on Demand" OR "Streaming media" OR "Delivers video content" OR "Streaming") AND ("H.264" OR "H.265" OR "VVC" OR "VP9" OR "AV1") AND ("RTMP" OR "HLS" OR "DASH" OR "WebRTC" OR "HAS") AND ("Quality of Experience" OR "Quality of service") AND ("Architecture" OR "System Architecture" OR "System design") AND ("Content Delivery Network" OR "CDN" OR "CDNS")
```

Resultado: Aproximadamente 654 artigos. A quantidade excessiva de resultados indicou que a string era muito genérica e precisava de maior especificidade.

- Iteração 2: Refinamento de Termos Visando aumentar a precisão dos resultados, a segunda iteração refinou os termos de busca. Foram incluídos descritores mais específicos, como Live Streaming e QoE, reconhecendo sua ampla utilização na literatura técnica.

```
String 2: ("Video on Demand "OR "Streaming" OR "Live Streaming") AND ("H.264" OR "H.265" OR "VVC" OR "VP9" OR "AV1" OR "RV40") AND ("RTMP" OR "HLS" OR "DASH" OR "WEBRTC") AND ("Architecture" OR "System Architecture" OR "System design") AND ("Content Delivery Network" OR "CDN" OR "CDNS") AND ("QUALITY OF EXPERIENCE" OR "QOE")
```

Resultado: Foram escolhidos 222 artigos. A redução foi significativa, mas alguns dos artigos retornados da busca, foram considerados demasiadamente fora do tema.

- Iteração 3: Foco em Protocolos Modernos Nesta etapa, optou-se pela remoção do protocolo Real-Time Messaging Protocol (RTMP) da string de busca. Esta decisão fundamentou-se no foco do trabalho em arquiteturas de streaming modernas baseadas em Hypertext Transfer Protocol (HTTP), dado que o RTMP tem entrado em desuso para entrega final ao usuário.

```
String 3: ("Video on Demand "OR "Streaming" OR "Live Streaming") AND ("H.264" OR "H.265" OR "VVC" OR "VP9" OR "AV1" OR "RV40") AND ("HLS" OR "DASH" OR "WEBRTC") AND ("Architecture" OR "System Architecture" OR "System design")
```

```
AND ("Content Delivery Network" OR "CDN" OR "CDNS") AND ("QUALITY OF EXPERIENCE" OR "QOE")
```

Resultado: Aproximadamente 217 artigos. A alteração resultou em um conjunto de documentos mais alinhado com as tecnologias contemporâneas de distribuição de vídeo, eliminando ruído provocado por estudos focados em tecnologias legadas.

- Iteração 4 e 5: Introdução de Novas Tecnologias

A busca foi reorientada para protocolos emergentes como Warp e o protocolo de transporte Quick UDP Internet Connections (QUIC), o qual é fundamental para o streaming de baixa latência, bem como para o Media over QUIC (MOQ). O bloco de codecs foi temporariamente removido e depois reavaliado.

```
String 5: ("Video on Demand "OR "Streaming" OR "Live Streaming") AND ("Warp" OR "MOQ" OR "HLS" OR "DASH") AND ("Architecture" OR "System Architecture" OR "System design") AND ("QUIC") AND ("Content Delivery Network" OR "CDN" OR "CDNS") AND ("QUALITY OF EXPERIENCE" OR "QOE")
```

Resultado: Aproximadamente 131 artigos. A inclusão explícita do protocolo QUIC direcionou a busca para investigações de ponta sobre baixa latência e transporte moderno, elevando a relevância média dos artigos recuperados.

- Iteração 6: String Final e Validação

A string de busca final consolidou os termos que demonstraram maior efetividade na recuperação de estudos relevantes nas etapas anteriores. Esta versão otimizada foi então adaptada para a sintaxe específica de cada base de dados selecionada, garantindo a consistência da busca através das diferentes plataformas.

A execução da busca foi realizada individualmente em cada base de dados, respeitando suas particularidades de sintaxe e limitações de campos de pesquisa. Abaixo, apresentam-se as adaptações da string para o Google Scholar e IEEE Xplore, exemplificando o processo: Observa-se que a sintaxe de busca varia significativamente entre as bases. O Google Scholar exige strings mais simplificadas e possui limitações no uso de operadores booleanos complexos, enquanto a IEEE Xplore permite construções mais robustas com aninhamento de termos. A adaptação foi necessária para manter a equivalência semântica da busca

## em todas as plataformas.

```
String 6 (Scholar): ("Video on Demand "OR "Streaming") AND ("MOQ" OR "HLS" OR "WARP" OR "DASH") AND ("Architecture") AND ("QUIC") AND ("CDN") AND ("QOE") String 6 (IEEE): AND (HLS OR DASH OR MOQ OR Warp) AND (CDN OR "Content Delivery Network") AND ("Quality of Experience" OR QoE))
```

Resultado: Após a execução da string final adaptada para cada base de dados (IEEE, ACM, SpringerLink, ScienceDirect) e a remoção de 16 duplicatas, chegou-se a um total de 150 referências para a fase de seleção (Tabela 1). Este número foi considerado adequado para uma análise aprofundada.

Tabela 1 - Resultados da busca de artigos por base de dados.

| Base de Dados            | Artigos Encontrados |
| ------------------------ | ------------------- |
| Google Scholar           | 104                 |
| IEEE Xplore              | 5                   |
| ACM Digital Library      | 33                  |
| SpringerLink             | 3                   |
| ScienceDirect (Elsevier) | 5                   |
| Total Bruto              | 150                 |

Fonte: Próprio autor.

Os resultados de cada busca foram exportados, em formato '.bib' ou '.csv', e consolidados em uma ferramenta de gerenciamento de referências chamado jabref, com o intuito de facilitar a remoção automatizada e manual de duplicatas e leitura dos artigos.

## 2.3 Etapa 3: Seleção e Triagem dos Artigos

Os artigos coletados passaram por um processo de filtragem sistemático e em múltiplas etapas para garantir que apenas os estudos mais relevantes fossem incluídos na análise final.

- Triagem Inicial (Título e Resumo): Nesta primeira fase de seleção, os títulos e resumos de todos os artigos recuperados foram examinados. O objetivo foi eliminar estudos claramente irrelevantes ou fora do escopo, classificando-os preliminarmente como 'potencialmente relevante' ou 'excluído'.
- Triagem Secundária (Introdução e Conclusão): Para os artigos aprovados na triagem inicial, realizou-se uma leitura focalizada da Introdução e da Conclusão. Esta etapa permitiu uma avaliação mais precisa da aderência do estudo às Questões de Pesquisa, sem a necessidade de leitura integral imediata, otimizando o processo de seleção.

## 2.4 Etapa 4: Leitura Completa e Avaliação da Qualidade

Os artigos selecionados nas etapas de triagem foram submetidos à leitura integral. Nesta fase, aplicou-se um rigoroso checklist de qualidade para determinar a inclusão final do estudo na síntese. Para quantificar a aderência de cada trabalho aos critérios de qualidade estabelecidos, utilizou-se uma Escala Likert de 5 pontos (LIKERT, 1932). Esta abordagem metodológica permite uma avaliação mais nuançada do que uma simples classificação binária, atribuindo pontuações baseadas no grau de concordância com as afirmativas de qualidade.

## · Definição dos Critérios de inclusão e exclusão

Para formalizar a avaliação da qualidade na Etapa 4, foi instrumento (Tabela 2) baseado nos critérios extraídos das QPs.

desenvolvido um

- Cada artigo foi avaliado em relação a um conjunto de 8 afirmativas, utilizando uma Escala Likert de 5 pontos. Esta abordagem permite uma pontuação mais granular da adesão de cada estudo, em vez de uma avaliação binária (sim/não).

A escala utilizada para pontuar cada Critério de Qualidade (CQ) é definida como:

- (1) Discordo Totalmente (O artigo não aborda o critério)
- (2) Discordo (O artigo apenas cita o critério, sem relevância)
- (3) Neutro (O artigo aborda o critério de forma secundária)
- (4) Concordo (O artigo aborda o critério de forma clara e relevante)
- (5) Concordo Totalmente (O critério é um dos focos centrais do artigo)

Tabela 2 - Checklist de Qualidade (CQs) para Avaliação dos Artigos

| ID  | Critério                        | Afirmativa de Avaliação (Escala Likert 1-5)                                                                                                        |
| --- | ------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| CQ1 | Relevância da Arquitetura       | O artigo aborda a concepção, componentes ( pipeline ) ou avaliação de arquiteturas de streaming de vídeo.                                          |
| CQ2 | Protocolos e Codecs (QP1, QP2)  | O artigo discute ou compara protocolos de streaming e/ou codecs de vídeo.                                                                          |
| CQ3 | Métricas (Desempenho/QoE) (QP2) | O artigo define, coleta ou analisa métricas de Desempenho (e.g., latência) ou de QoE (e.g., start-up time , buffering ).                           |
| CQ4 | Discussão de Trade-offs         | O artigo aborda a análise de trade-offs entre compressão/qualidade, consumo de recursos e latência (foco central do TCC).                          |
| CQ5 | Tecnologias Open-Source (QP3)   | O artigo menciona, utiliza ou compara ferramentas/bibliotecas open-source (e.g., FFmpeg) relevantes para a implementação.                          |
| CQ6 | Parametrização                  | O artigo trata de arquiteturas que permitem a variação controlada de parâmetros (e.g., bitrate , resolução) para investigação sistemática.         |
| CQ7 | Distribuição/CDN                | O artigo discute aspectos de distribuição de conteúdo, como o uso de CDNs.                                                                         |
| CQ8 | Algoritmos ABR                  | O artigo discute ou aborda a concepção de algoritmos de taxa de bits adaptável (ABR) que determinam a qualidade da requisição no próximo segmento. |

Fonte: Próprio autor.

A pontuação total de cada artigo foi calculada somando-se os valores atribuídos a

cada CQ, resultando em uma pontuação variando de 8 a 40 pontos. Para a seleção final, estabeleceu-se um ponto de corte de 32 pontos (média 4,0 por critério), excluindo-se da síntese os trabalhos que não atingiram este limiar de relevância.

## 2.5 Etapa 5: Seleção Final, Extração e Síntese dos Dados

Na etapa final, as informações dos artigos selecionados foram extraídas de forma estruturada e consolidadas para responder às questões de pesquisa.

- Extração e Síntese de Dados: Na etapa final, as informações dos artigos selecionados foram extraídas de forma estruturada utilizando um formulário padronizado (planilha eletrônica). Este instrumento foi projetado para capturar dados essenciais que respondessem diretamente às Questões de Pesquisa (QPs), garantindo a rastreabilidade e a consistência do processo.

As leituras foram organizadas em duas etapas finais de refinamento. Inicialmente, 36 artigos foram selecionados para leitura completa. Deste conjunto, 19 artigos foram mantidos para a extração de dados, sendo que 6 foram excluídos por indisponibilidade de acesso ao texto completo e 11 por não atenderem aos critérios de qualidade mínima após análise detalhada.

A Tabela 3 apresenta os artigos que obtiveram pontuação superior no checklist de qualidade (Total ≥ 32), destacando-se pela relevância e rigor metodológico.

Tabela 3 - Artigos com Pontuação de Qualidade Superior (Total ≥ 32)

| Título do Artigo                                                                                                                                                | Pontuação Total |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| A dataset for analyzing streaming media performance over HTTP/3 browsers                                                                                        | 35              |
| An End-to-End Pipeline Perspective on Video Streaming in Best-Effort Networks: A Survey and Tutorial                                                            | 36              |
| Cloud media video encoding: review and challenges                                                                                                               | 39              |
| Content steering: Leveraging the computing continuum to support adaptive video streaming                                                                        | 40              |
| HAS: A Review on Current Advances and Future Challenges                                                                                                         | 37              |
| Improved Video Broadcasting for multi-homed users in broadband radio networks                                                                                   | 32              |
| Is QUIC Quicker with HTTP/3? An Empirical Analysis of Quality of Experience with DASH Video Streaming                                                           | 36              |
| Multimedia Streaming in Software-Defined Networking(SDN)/Network Function Virtualization(NFV) and 5G Networks: Machine Learning for Managing Big Data Streaming | 39              |
| Netflix, Amazon Prime, and YouTube: comparative study of streaming infrastructure and strategy                                                                  | 37              |
| Optimizing Video Delivery with Deep Reinforcement Learning (RL) for High Quality of Experience                                                                  | 36              |
| PRIOR: deep reinforced adaptive video streaming with attention-based throughput prediction                                                                      | 38              |
| QoE-Driven Adaptive Video Streaming: Architectures, Techniques, and Future Research Challenges Toward 6G Networks                                               | 36              |
| QoE-driven joint decision-making for multipath adaptive video streaming                                                                                         | 36              |
| Quality of Experience Assessment for Enhanced Video Streaming Services                                                                                          | 38              |
| The state of art and review on video streaming                                                                                                                  | 35              |
| To DASH, or Not to DASH? Optimal Video Bitrate Selection and Edge Network Caching in MEC-Empowered Slice-Enabled Networks                                       | 40              |
| Towards enabling cross-layer information sharing to improve today's content delivery systems                                                                    | 32              |
| Video Streaming Over QUIC: A Comprehensive Study                                                                                                                | 40              |
| Toward one-second latency: Evolution of live media streaming                                                                                                    | 40              |

Fonte: Próprio autor.