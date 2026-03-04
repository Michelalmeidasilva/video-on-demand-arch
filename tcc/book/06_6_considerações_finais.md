## CHAPTER 6: 6 CONSIDERAÇÕES FINAIS

O presente trabalho teve como objetivo central conceber, fundamentar e propor um protótipo de arquitetura de streaming de vídeo parametrizável, utilizando exclusivamente tecnologias de código aberto, para servir como plataforma de pesquisa na investigação experimental dos trade-offs entre desempenho, consumo de recursos computacionais e QoE do usuário final.

Para atingir este objetivo, adotou-se uma metodologia mista, estruturada em duas fases complementares. A primeira fase, de caráter exploratório, concentrou-se no estabelecimento das bases teóricas e metodológicas do estudo. Realizou-se uma RSL rigorosa, seguindo o protocolo proposto por Neiva e Silva (2016), que resultou na identificação e análise de 19 artigos de alta relevância (pontuação superior a 32 pontos na escala Likert aplicada). Este processo permitiu mapear o estado da arte em arquiteturas de streaming , protocolos de transporte adaptativo (DASH, HLS), codecs de vídeo modernos (H.264, HEVC, AV1), métricas de QoE e ferramentas de código aberto disponíveis.

A partir da síntese do conhecimento extraído da RSL, elaborou-se o referencial teórico que fundamenta tecnicamente a proposta. Foram abordados em profundidade os conceitos de streaming de vídeo (VoD e Live ), as fontes de latência no pipeline end-to-end , as tecnologias de compressão de vídeo e suas implicações em eficiência energética, os protocolos de streaming em suas três etapas (contribuição, ingestão e distribuição), os algoritmos de ABR, as arquiteturas de CDN e Edge Computing , e as métricas objetivas e subjetivas de QoE.

Com base neste alicerce teórico, foi concebida a arquitetura do protótipo, estruturada em seis módulos : ingestão, transcodificação, empacotamento, monitoramento/telemetria, distribuição e reprodução. Cada módulo foi detalhado em termos de tecnologias selecionadas, justificativas técnicas e parâmetros configuráveis. A escolha da stack tecnológica priorizou ferramentas maduras e amplamente adotadas pela comunidade, como FFmpeg para transcodificação, Shaka Packager para empacotamento CMAF, Nginx para distribuição HTTP, e dash.js para reprodução adaptativa no navegador.

## 6.1 Reflexão sobre os Objetivos

Nesta seção, retomam-se o objetivo geral e os objetivos específicos estabelecidos na introdução, avaliando-se o grau de atendimento de cada um ao final desta primeira fase da pesquisa (TCC-I).

## 6.1.1 Objetivo Geral

O objetivo geral deste trabalho consiste em conceber, fundamentar e propor uma arquitetura de streaming de vídeo, utilizando tecnologias de código aberto, para servir como plataforma de pesquisa na investigação experimental dos trade-offs entre desempenho, consumo de recursos computacionais e QoE do usuário final. Constata-se que este objetivo foi parcialmente atendido, respeitando a estruturação bifásica do trabalho. A arquitetura foi concebida, fundamentada teoricamente e teve sua estrutura proposta no Capítulo 4. Contudo, o detalhamento operacional da emulação do ambiente e estratégias de cache e balanceamento, bem como a instrumentação dos clientes, serão detalhados e concretizados na segunda fase (TCC-II), viabilizando a investigação dos trade-offs conforme o planejamento metodológico.

## 6.1.2 Objetivos Específicos

A seguir, apresenta-se o status de atendimento de cada objetivo específico definido para a primeira fase do trabalho:

1. Realizar RSL : Este objetivo foi plenamente atendido, uma vez que a RSL foi conduzida seguindo rigorosamente o protocolo de Neiva e Silva (2016), resultando na seleção de 19 artigos de alta qualidade (pontuação ≥ 32). O processo está documentado no Capítulo 2 (Metodologia), com detalhamento das 6 iterações de refinamento da string de busca e dos critérios de avaliação baseados em escala Likert.
2. Analisar comparativamente as tecnologias e ferramentas open-source disponíveis para cada etapa do pipeline de vídeo (ingestão, transcodificação, empacotamento e reprodução), selecionando a stack

## tecnológica mais adequada à solução proposta :

Este objetivo foi atendido através da realização da análise comparativa consolidada no Capítulo 3 (Referencial Teórico), abrangendo codecs (H.264, HEVC, AV1, VP9, VVC), protocolos (DASH, HLS, HTTP/3), servidores (Nginx, Caddy) e players (dash.js, Shaka Player, hls.js). A stack selecionada está documentada na Tabela 4.1 do Capítulo 4.

3. Definir os requisitos funcionais e não funcionais da arquitetura, estabelecendo métricas-alvo para suportar escalabilidade e disponibilidade.

Este objetivo foi atendido com a definição dos requisitos, que estão implícitos na descrição de cada módulo da arquitetura (Capítulo 4). As métricas-alvo de QoE ( startup time , rebuffering , bitrate médio) e de desempenho (utilização de CPU/memória, latência) foram estabelecidas na seção de Instrumentação e Monitoramento.

4. Projetar o modelo arquitetural da solução de streaming VOD, detalhando o fluxo de dados desde a origem ( storage/origin server ) até a borda ( edge /CDN), incluindo estratégias de cache e balanceamento de carga.

Este objetivo foi atendido, tendo sido o modelo arquitetural projetado e apresentado no Capítulo 4 (Protótipo Arquitetural), com detalhamento dos seis módulos funcionais (ingestão, transcodificação, empacotamento, distribuição e reprodução), fluxo de dados e estratégias de distribuição via CDN.

Dos quatro objetivos específicos definidos para a Fase 1 (TCC-I), todos foram plenamente atendidos. Conclui-se, portanto, que os objetivos estabelecidos para esta primeira etapa foram cumpridos de forma satisfatória, estabelecendo uma base sólida para a continuidade do trabalho.

Os demais Objetivos específicos serão atendidos na Fase 2 (TCC-II).

## 6.2 Reflexão sobre as Contribuições

As contribuições deste trabalho podem ser categorizadas em três dimensões principais:

## 6.2.1 Contribuição Metodológica

A condução de uma RSL com rigor metodológico, documentando detalhadamente o processo iterativo de refinamento da string de busca (6 iterações), os critérios de qualidade baseados em escala Likert, e a síntese estruturada dos resultados. Este processo, além de fundamentar o presente estudo, serve como referência metodológica para futuras pesquisas na área de streaming de vídeo.

## 6.2.2 Contribuição Técnica

A proposição de uma arquitetura de referência modular e baseada integralmente em tecnologias de código aberto. Diferentemente das soluções comerciais de 'caixa-preta', a arquitetura proposta oferece transparência total sobre o pipeline de processamento, permitindo a investigação detalhada das relações de causa e efeito entre parâmetros de configuração ( codec , bitrate , duração de segmentos) e métricas de desempenho e QoE. A documentação detalhada da stack tecnológica, incluindo justificativas para cada escolha, facilita a replicação e extensão do trabalho por outros pesquisadores.

## 6.2.3 Contribuição Científica

A sistematização do conhecimento sobre os trade-offs fundamentais em sistemas de streaming , consolidando informações dispersas na literatura em um referencial teórico coeso e atual. A análise crítica das tendências emergentes, como o uso de novas técnicas em algoritmos ABR, a adoção de HTTP/3 (QUIC), posiciona o trabalho no contexto das discussões mais recentes da área.

## 6.3 Reflexão sobre as Limitações

É fundamental reconhecer as limitações inerentes ao escopo e à metodologia adotados neste trabalho:

## 6.3.1 Escopo Limitado a VoD

A arquitetura proposta foi concebida prioritariamente para cenários de VoD. Embora os fundamentos teóricos abranjam Live Streaming , a implementação e validação experimental de cenários de transmissão ao vivo, especialmente de baixa e ultra-baixa latência, não fazem parte do escopo desta fase inicial. Esses cenários impõem requisitos adicionais significativos, como a necessidade de codificação em tempo real, empacotamento de baixa latência (Low-Latency HLS, Low-Latency DASH) e gerenciamento agressivo de buffers no cliente.

## 6.3.2 Ambiente Controlado vs. Produção Real

Os experimentos planejados para a fase subsequente (TCC-II) serão conduzidos em ambientes controlados, potencialmente em laboratório ou em infraestrutura de nuvem simulada. Embora essa abordagem permita o isolamento de variáveis e a reprodutibilidade dos resultados, ela não captura a complexidade e a imprevisibilidade das condições reais de rede enfrentadas por usuários finais, como variações bruscas de largura de banda em redes móveis, interferências em Wi-Fi doméstico, ou a heterogeneidade de dispositivos de reprodução.

## 6.3.3 Conjunto Limitado de Codecs

A análise comparativa será restrita a três codecs (H.264, HEVC, AV1). Codecs emergentes como VVC (H.266) e codecs especializados para aplicações específicas (ex: VP9 para WebRTC) não foram incluídos devido a limitações de complexidade adicional que introduziriam na análise.

## 6.3.4 Métricas de QoE

As métricas de QoE coletadas serão predominantemente objetivas ( startup time , rebuffering , bitrate médio). A avaliação subjetiva através de testes com usuários reais não está prevista nesta fase, embora seja reconhecida como complementar e desejável para uma compreensão mais holística da experiência do usuário.

## 6.4 Cronograma

A primeira fase do trabalho (TCC-I) foi planejada conforme o cronograma exposto na figura 4, abrangendo o período de agosto a novembro de 2025.

Figura 10 - Cronograma Executado do TCC-I

![Image](/Users/user/workspace-personal/video-on-demand-arch/tcc/book/images/image_000009_a83b51010cecaf1f5f8abcd3da64d39e694784b472483e764016cd8a617d77be.png)

Fonte: Elaborado pelo autor.

Apesar do cronograma ter sido definido de tal forma, as atividades de RSL e de elaboração do Referencial Teórico demandaram um tempo superior ao estimado inicialmente, sendo concluídas após o prazo estabelecido no cronograma. Essa extensão do prazo foi necessária para executar a RSL e o Referêncial teórico.

Consequentemente, a execução real do projeto seguiu um padrão temporal distinto do planejado, com as etapas de concepção e detalhamento da arquitetura sendo finalizadas em meados de novembro. Apesar das extrapolações de datas, as entregas essenciais foram realizadas, estabelecendo uma base sólida para a continuidade do trabalho.

A Tabela 7 apresenta o comparativo entre o cronograma planejado e a execução efetiva das atividades.

Tabela 7 - Cronograma de Planejamento vs. Execução

| Atividade                               | Planejado     | Executado     |
| --------------------------------------- | ------------- | ------------- |
| RSL                                     | 28/08 a 25/09 | 28/08 a 06/11 |
| Seleção de ferramentas e experimentação | 26/09 a 14/10 | 06/11 a 09/11 |
| Projeto de arquitetura                  | 14/10 a 31/10 | 09/11 a 20/11 |
| Protótipo de Validação de Conceito      | 01/11 a 25/11 | 20/11 a 25/11 |

Fonte: Elaborado pelo autor.

A segunda fase do trabalho (TCC-II) está planejada para ser desenvolvida ao longo de aproximadamente 4 meses, com início previsto para o primeiro semestre de 2025. O cronograma apresentado na figura 11 detalha as principais atividades a serem realizadas, organizadas em ordem cronológica e com estimativa de duração em semanas.

Este cronograma é uma estimativa inicial e poderá ser ajustado conforme o andamento do trabalho e eventuais imprevistos. As atividades foram organizadas de forma sequencial e incremental, permitindo que cada etapa forneça os insumos necessários para a seguinte.

Figura 11 - Cronograma do TCC-II

![Image](/Users/user/workspace-personal/video-on-demand-arch/tcc/book/images/image_000010_4e749dd93ea749a5220e491c0917a7152ff488d08764aabfdf34131664a27b80.png)

Fonte: Elaborado pelo autor.

## 6.5 Trabalhos Futuros

Os resultados desenvolvidos neste trabalho poderão abrir algumas possibilidades para investigações futuras, sendo elas:

## 6.5.1 Extensão para Live Streaming

A adaptação da arquitetura para suportar transmissões ao vivo, com foco especial em cenários de baixa latência (1-10s) e ultra-baixa latência (&lt;1s). Isso envolverá a integração de protocolos de contribuição, a implementação de empacotamento de baixa latência, e a avaliação de algoritmos ABR otimizados para minimizar a latência fim-a-fim sem comprometer a estabilidade da reprodução.

## 6.5.2 Suporte a Vídeos Imersivos e Volumétricos

A extensão da arquitetura para suportar formatos emergentes de vídeo, como vídeo 360 graus e realidade virtual. Esses formatos impõem desafios em termos de largura de banda, latência e protocolos recentes que podem ser utilizados.

## 6.6 Conclusão Parcial

O desenvolvimento deste trabalho permitiu uma compreensão aprofundada dos desafios técnicos, arquiteturais e metodológicos envolvidos na concepção de sistemas de streaming de vídeo de alta escala. A RSL evidenciou que, embora existam avanços significativos em componentes individuais ( codecs , protocolos, algoritmos ABR), persiste uma lacuna na integração holística desses elementos em arquiteturas abertas e bem documentadas.

A arquitetura proposta busca preencher essa lacuna, oferecendo uma plataforma de pesquisa que equilibra rigor técnico, modularidade e acessibilidade. Ao priorizar tecnologias de código aberto e documentar detalhadamente as decisões de design , este trabalho contribui para a democratização do conhecimento em streaming de vídeo, área historicamente dominada por soluções proprietárias.

Conclui-se que os objetivos estabelecidos para a primeira fase (TCC-I) foram plenamente atingidos: o referencial teórico foi consolidado, a metodologia de pesquisa foi rigorosamente aplicada, e o protótipo da arquitetura foi concebida e detalhada. A fase subsequente (TCC-II) focará na implementação integral do sistema, na execução dos experimentos planejados e na análise quantitativa dos trade-offs identificados, validando empiricamente as hipóteses e contribuições propostas neste trabalho.

## REFERÊNCIAS

ALSADER, M.; BARAKABITZE, A. A.; MKWAWA, I.-H. Qoe-driven adaptive video streaming: Architectures, techniques, and future research challenges toward 6g networks. IEEE Access , 2025.

Amazon Web Services. AWS Elemental MediaPackage . 2025. Acesso em: 17 dez. 2025. Disponível em: https://aws.amazon.com/mediapackage/.

BARAKABITZE, A.; HINES, A. Multimedia Streaming in SDN/NFV and 5G Networks: Machine Learning for Managing Big Data Streaming . [S.l.]: John Wiley &amp; Sons, 2022.

BELSHE, M.; PEON, R.; THOMSON, M. Hypertext Transfer Protocol Version 2 (HTTP/2) . [S.l.], 2015. Disponível em: https://www.rfc-editor.org/info/rfc7540.

BENTALEB, A. et al. Toward one-second latency: Evolution of live media streaming. IEEE Communications Surveys &amp; Tutorials , IEEE, 2025.

BISHOP, M. HTTP/3 . [S.l.], 2022. Disponível em:

https://www.rfc-editor.org/info/rfc9114.

CADDY. Caddy Web Server . 2025. Acesso em: 17 dez. 2025. Disponível em: https://caddyserver.com/.

ERICSSON. Exploring mobile traffic trends 2020-2024 . 2024. In: Ericsson Mobility Report . Acesso em: 27 agosto. 2025. Disponível em: Exploring mobile traffic trends 2020-2.

FARAHANI, R. et al. Cp-steering: Cdn-and protocol-aware content steering solution for http adaptive video streaming. In: Proceedings of the 2nd Mile-High Video Conference . [S.l.: s.n.], 2023. p. 149-150.

FIELDING, R. et al. Hypertext Transfer Protocol - HTTP/1.1 . [S.l.], 1999. Disponível em: https://www.rfc-editor.org/info/rfc2616.

FIELDING, R.; LAFON, Y.; RESCHKE, J. Hypertext Transfer

Protocol (HTTP/1.1): Range Requests . [S.l.], 2014. Disponível em: https://www.rfc-editor.org/info/rfc7233.

FIELDING, R.; NOTTINGHAM, M.; RESCHKE, J. Hypertext

Transfer Protocol (HTTP/1.1): Caching . [S.l.], 2014. Disponível em: https://www.rfc-editor.org/info/rfc7234.

FIELDING, R.; RESCHKE, J. Hypertext Transfer Protocol

(HTTP/1.1): Authentication . [S.l.], 2014. Disponível em: https://www.rfc-editor.org/info/rfc7235.

FIELDING, R.; RESCHKE, J. Hypertext Transfer Protocol

(HTTP/1.1): Conditional Requests . [S.l.], 2014. Disponível em: https://www.rfc-editor.org/info/rfc7232.

FIELDING, R.; RESCHKE, J. Hypertext Transfer Protocol

(HTTP/1.1): Message Syntax and Routing . [S.l.], 2014. Disponível em: https://www.rfc-editor.org/info/rfc7230.

FIELDING, R.; RESCHKE, J. Hypertext Transfer Protocol

(HTTP/1.1): Semantics and Content . [S.l.], 2014. Disponível em: https://www.rfc-editor.org/info/rfc7231.

IYENGAR, J.; THOMSON, M. QUIC: A UDP-Based Multiplexed and Secure Transport . [S.l.], 2021. Disponível em: https://www.rfc-editor.org/info/rfc9000.

KITCHENHAM, B. A. Systematic review in software engineering: where we are and where we should be going. In: Proceedings of the 2nd International Workshop on Evidential Assessment of Software Technologies . New York, NY, USA: Association for Computing Machinery, 2012. (EAST '12), p. 1-2. ISBN 9781450315098. Disponível em: https://doi.org/10.1145/2372233.2372235.

LAGHARI, A. A. et al. The state of art and review on video streaming. Journal of High Speed Networks , v. 29, n. 3, p. 211-236, 2023.

LIKERT, R. A technique for the measurement of attitudes. Archives of psychology , v. 140, p. 1-55, 1932.

LiteSpeed Technologies. LiteSpeed Web Server . 2025. Acesso em: 17 dez. 2025. Disponível em: https://www.litespeedtech.com/.

MOINA-RIVERA, W. et al. Cloud media video encoding: review and challenges. Multimedia Tools and Applications , v. 83, n. 34, p. 81231-81278, 2024.

NEIVA, F. W.; SILVA, R. L. d. S. da. Revisão Sistemática da Literatura em Ciência da Computação: Um Guia Prático . [S.l.], 2016.

NGINX. Nginx . 2025. Acesso em: 17 dez. 2025. Disponível em: https://nginx.org/.

PERONI, L.; GORINSKY, S. An end-to-end pipeline perspective on video streaming in best-effort networks: A survey and tutorial. ACM Comput. Surv. , Association for Computing Machinery, New York, NY, USA, v. 57, n. 12, jul. 2025. Disponível em: https://doi.org/10.1145/3742472.

PRODANOV, C. C.; FREITAS, E. C. d. Metodologia do trabalho científico: métodos e técnicas da pesquisa e do trabalho acadêmico . 2. ed. Novo Hamburgo: Feevale, 2013.

RODRIGUES-FILHO, R. et al. Content steering: Leveraging the computing con-tinuum to support adaptive video streaming. Minicursos do XLII Simpósio Brasileiro de Redes de Computadores e Sistemas Distribuídos. XLIed.: SBC , p. 1-39, 2024.

Shaka Project. Shaka Packager . 2025. Acesso em: 17 dez. 2025. Disponível em: https://github.com/shaka-project/shaka-packager.

SUMAN, P.; MOON, Y.-S.; CHOI, M.-J. Netflix, amazon prime, and youtube: comparative study of streaming infrastructure and strategy. Journal of Information Processing Systems , v. 18, n. 6, p. 729-740, 2022.

The Apache Software Foundation. Apache HTTP Server Project . 2025. Acesso em: 17 dez. 2025. Disponível em: https://httpd.apache.org/.

THOMSON, M.; BENFIELD, C. HTTP/2 . [S.l.], 2022. Disponível em: https://www.rfc-editor.org/info/rfc9113.

TIMMERER, C. et al. Http adaptive streaming: A review on current advances and future challenges. ACM Trans. Multimedia Comput. Commun. Appl. , New York, NY, USA, v. 21, n. 7, jul. 2025. ISSN 1551-6857.

Unified Streaming. Unified Streaming Platform . 2025. Acesso em: 17 dez. 2025. Disponível em: https://www.unified-streaming.com/.