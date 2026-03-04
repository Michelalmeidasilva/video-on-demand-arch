# Mestre - TCC_2___STREAMING_VIDEO

## Resumo do Projeto
Este documento serve como índice para a documentação modularizada do livro 'TCC_2___STREAMING_VIDEO'.

## Sumário
- [Capítulo 1: 1 INTRODUÇÃO](01_1_introdução.md)
- [Capítulo 2: 2 SISTEMATIZAÇÃO E AVALIAÇÃO QUALITATIVA DA LITERATURA SOBRE ARQUITETURAS DE STREAMING](02_2_sistematização_e_avaliação_qualitativa_da_literatura_sobre_arquiteturas_de_streaming.md)
- [Capítulo 3: 3 REFERENCIAL TEÓRICO](03_3_referencial_teórico.md)
- [Capítulo 4: 4 PROTÓTIPO ARQUITETURAL](04_4_protótipo_arquitetural.md)
- [Capítulo 5: 5 ESTUDO DE CASO](05_5_estudo_de_caso.md)
- [Capítulo 6: 6 CONSIDERAÇÕES FINAIS](06_6_considerações_finais.md)

---

## Conteúdo Inicial / Prefácio

## UNIVERSIDADE FEDERAL DO PAMPA BACHARELADO EM ENGENHARIA DE COMPUTAÇÃO

## MICHEL ALMEIDA DA SILVA

## ESTUDO DE CASO DE UMA ARQUITETURA DE STREAMING DE VÍDEO PARAMETRIZÁVEL: ANÁLISE DE TRADE-OFFS ENTRE DESEMPENHO E QUALIDADE DE EXPERIÊNCIA

## Bagé 2026

## MICHEL ALMEIDA DA SILVA

## ESTUDO DE CASO DE UMA ARQUITETURA DE STREAMING DE VÍDEO PARAMETRIZÁVEL: ANÁLISE DE TRADE-OFFS ENTRE DESEMPENHO E QUALIDADE DE EXPERIÊNCIA

Trabalho de Conclusão de Curso apresentado ao curso de Bacharelado em Engenharia de Computação como requisito parcial para a obtenção do grau de Bacharel em Engenharia de Computação.

Orientador: Leonardo Bidese de Pinho

Bagé 2026

Ficha catalográfica elaborada automaticamente com os dados fornecidos pelo(a) autor(a) através do Módulo de Biblioteca do Sistema GURI (Gestão Unificada de Recursos Institucionais).

--

Almeida da Silva, Michel

ESTUDO DE CASO DE UMA ARQUITETURA DE STREAMING DE VÍDEO PARAMETRIZÁVEL: ANÁLISE DE TRADE-OFFS ENTRE DESEMPENHO E QUALIDADE DE EXPERIÊNCIA / Michel Almeida da Silva.

-2026.

73 f.: il.

Orientador:

Leonardo Bidese de Pinho

Trabalho de Conclusão de Curso (Graduação) -Universidade Federal do Pampa, Campus Bagé, Bacharelado em Engenharia de Computação, 2026.

- I. Leonardo Bidese de Pinho. II. Título.

## MICHEL ALMEIDA DA SILVA

## ESTUDO DE CASO DE UMA ARQUITETURA DE STREAMING DE VÍDEO PARAMETRIZÁVEL: ANÁLISE DE TRADE-OFFS ENTRE DESEMPENHO E QUALIDADE DE EXPERIÊNCIA

Trabalho de Conclusão de Curso apresentado ao curso de Bacharelado em Engenharia de Computação como requisito parcial para a obtenção do grau de Bacharel em Engenharia de Computação.

Trabalho de Conclusão de Curso defendido e aprovado em: 12 de Dezembro de 2025.

Banca examinadora:

Prof. Dr. Leonardo Bidese de Pinho Orientador UNIPAMPA

Prof. Dr. Bruno Silveira Neves UNIPAMPA

Prof. Dr. Diego Leonel Cadette Dutra COPPE/UFRJ

Dedico este trabalho primeiramente à memória de minha mãe, minha eterna inspiração e apoio. Ao meu pai, pelo exemplo de vida. Aos meus amigos, familiares e à minha namorada, que caminharam ao meu lado durante esta jornada acadêmica.

## AGRADECIMENTOS

A realização deste trabalho não seria possível sem a presença e o incentivo de pessoas especiais.

Agradeço de coração à minha família, em especial à minha irmã Angelica, ao Ressier, à Diene e à minha tia Terezinha e a Nilza. O apoio de vocês foi essencial para que eu chegasse até aqui.

Um agradecimento especial à minha namorada, Amália. Obrigado por ser meu porto seguro, pela motivação diária e por todo o apoio inestimável durante a elaboração deste TCC.

Ao meu orientador, Prof. Dr. Leonardo Bidese de Pinho, minha sincera gratidão. Obrigado por todo o suporte ao longo da minha trajetória acadêmica e pela orientação precisa que possibilitou o desenvolvimento deste estudo.

Por fim, estendo meus agradecimentos aos meus colegas de faculdade, que tornaram essa caminhada mais leve e enriquecedora através da amizade e do aprendizado compartilhado.

## RESUMO

O consumo de vídeo domina o tráfego global da Internet, impondo desafios significativos à eficiência das arquiteturas de streaming . Diante da complexidade e da carência de ferramentas abertas para análise, este trabalho propôs o desenvolvimento de uma arquitetura de streaming de vídeo parametrizável como plataforma de pesquisa. O objetivo central foi conceber e propor um protótipo arquitetural, utilizando tecnologias de código aberto, que será implementado e analisado para investigar experimentalmente os trade-offs entre desempenho, consumo de recursos computacionais e Qualidade de Experiência (QoE) do usuário. A metodologia adotada é mista, dividida em duas fases: uma exploratória (TCC-I), focada na revisão sistemática da literatura e na proposição do modelo arquitetural; e uma fase descritiva-explicativa (TCC-II), que consistirá na implementação do protótipo e na execução de um estudo de caso instrumental. Na primeira fase (TCC-I), foi realizada uma Revisão Sistemática da Literatura que identificou e analisou 19 artigos de alta relevância, consolidando o referencial teórico sobre protocolos, codecs e métricas de QoE. Com base nessa fundamentação, foi concebida e detalhada uma arquitetura modular que abrange todo o pipeline de vídeo. O pipeline do protótipo inicia através de um módulo com a ingestão e transcodificação de conteúdos via FFmpeg, gerando múltiplas representações de qualidade bitrate ladder . Em seguida, o Shaka Packager realiza o empacotamento em formato CMAF, garantindo compatibilidade dual com os protocolos DASH e HLS. A distribuição é gerenciada pelo servidor Nginx, configurado para suportar HTTP/2 e HTTP/3 (QUIC) e simular cenários de CDN. Por fim, a reprodução adaptativa é executada no navegador através da biblioteca dash.js, instrumentada para a coleta em tempo real de métricas de Qualidade de Experiência (QoE). Como contribuições preliminares, o trabalho sistematizou o conhecimento sobre arquiteturas de streaming e propôs uma alternativa aberta a soluções comerciais de caixa-preta. Na fase subsequente (TCC-II), será realizada a implementação integral do protótipo, a instrumentação para coleta de métricas e a execução de experimentos controlados para validar empiricamente a arquitetura e investigar as relações de causa e efeito no pipeline de streaming .

## Palavras-chave:

Streaming de Vídeo;

Qualidade de Experiência; Análise de Desempenho; Modelo Trade-offs de Streaming ; Codecs de Vídeo; Protocolos de Streaming .

Arquitetural;

## ABSTRACT

Video consumption dominates global Internet traffic, imposing significant challenges to the efficiency of streaming architectures. Given the complexity and scarcity of open tools for analysis, this work proposed the development of a parameterizable video streaming architecture as a research platform. The central objective was to design and propose an architectural prototype using open-source technologies, which will be implemented and analyzed to experimentally investigate the trade-offs between performance, computational resource consumption, and user Quality of Experience (QoE). The methodology adopted is mixed-method, divided into two phases: an exploratory phase (TCC-I), focused on a systematic literature review and the proposal of the architectural model; and a descriptive-explanatory phase (TCC-II), which will consist of implementing the prototype and conducting an instrumental case study. In the first phase (TCC-I), a Systematic Literature Review was conducted, identifying and analyzing 19 highly relevant articles, consolidating the theoretical framework on protocols, codecs, and QoE metrics. Based on this foundation, a modular architecture covering the entire video pipeline was designed and detailed. The prototype pipeline begins through a module with content ingestion and transcoding via FFmpeg, generating multiple quality representations (bitrate ladder). Next, Shaka Packager performs packaging in CMAF format, ensuring dual compatibility with DASH and HLS protocols. Distribution is managed by the Nginx server, configured to support HTTP/2 and HTTP/3 (QUIC) and simulate CDN scenarios. Finally, adaptive playback is executed in the browser using the dash.js library, instrumented for real-time collection of Quality of Experience (QoE) metrics. As preliminary contributions, the work systematized knowledge on streaming architectures and proposed an open alternative to commercial black-box solutions. In the subsequent phase (TCC-II), the prototype will be fully implemented, instrumented for metrics collection, and subjected to controlled experiments to empirically validate the architecture and investigate cause-and-effect relationships within the streaming pipeline.

Keywords: Video Streaming; Quality of Experience; Performance Analysis; Architectural Model; Streaming Trade-offs; Video Codecs; Streaming Protocols.

## LISTA DE FIGURAS

| Figura 1   | Fluxograma de RSL........................................................................................19   |
|------------|---------------------------------------------------------------------------------------------------------------|
| Figura 2   | Transmissão de dados entre cliente e servidor................................................30               |
| Figura 3   | Arquitetura Geral do Sistema de Streaming Proposto....................................51                      |
| Figura 4   | Módulo de Ingestão ........................................................................................53 |
| Figura 5   | Módulo de Transcodificação...........................................................................54       |
| Figura 6   | Módulo de Empacotamento............................................................................56         |
| Figura 7   | Módulo de Distribuição ..................................................................................57   |
| Figura 8   | Módulo de Reprodução ..................................................................................58     |
| Figura 9   | Módulo de Monitoramento.............................................................................60        |
| Figura 10  | Cronograma Executado do TCC-I..................................................................69             |
| Figura 11  | Cronograma do TCC-II ..................................................................................70     |

## LISTA DE ABREVIATURAS E SIGLAS

| ABR     | Adaptive Bitrate (Algoritmo de Adaptação de Taxa de Bits)                       |
|---------|---------------------------------------------------------------------------------|
| API     | Application Programming Interface (Interface de Programação de Aplicações)      |
| AV1     | AOMedia Video 1                                                                 |
| AVC     | Advanced Video Coding (Codificação de Vídeo Avançada)                           |
| AWS     | Amazon Web Services                                                             |
| CDN     | Content Delivery Network (Rede de Distribuição de Conteúdo)                     |
| CMAF    | Common Media Application Format (Formato Comum de Aplicação de Mídia)           |
| CORS    | Cross-Origin Resource Sharing (Compartilhamento de Recursos entre Origens)      |
| CQ      | Critério de Qualidade                                                           |
| CTE     | Chunked Transfer Encoding (Codificação de Transferência em Fragmentos)          |
| DASH    | Dynamic Adaptive Streaming over HTTP (Streaming Adaptativo Dinâmico sobre HTTP) |
| DASH-IF | DASH Industry Forum                                                             |
| DNE     | DASH Network Elements (Elementos de Rede DASH)                                  |
| DRM     | Digital Rights Management (Gerenciamento de Direitos Digitais)                  |
| E2E     | End-to-End (Ponta a Ponta)                                                      |
| GGC     | Google Global Cache                                                             |
| GOP     | Group of Pictures (Grupo de Imagens)                                            |
| HAS     | HTTP Adaptive Streaming (Streaming Adaptativo HTTP)                             |
| HDR     | High Dynamic Range (Alta Faixa Dinâmica)                                        |
| HESP    | High Efficiency Streaming Protocol (Protocolo de Streaming de Alta Eficiência)  |

| HEVC      | High Efficiency Video Coding (Codificação de Vídeo de Alta Eficiência)   |
|-----------|--------------------------------------------------------------------------|
| HLS       | HTTP Live Streaming (Transmissão ao Vivo HTTP)                           |
| HTTP      | Hypertext Transfer Protocol (Protocolo de Transferência de Hipertexto)   |
| HTTPS     | Hypertext Transfer Protocol Secure (HTTP Seguro)                         |
| MOQ       | Media over QUIC (Mídia sobre QUIC)                                       |
| MOS       | Mean Opinion Score (Pontuação Média de Opinião)                          |
| MPEG      | Moving Picture Experts Group                                             |
| MPEG-DASH | Moving Picture Experts Group - Dynamic Adaptive Streaming over HTTP      |
| MPEG-SAND | Server and Network-Assisted DASH                                         |
| MPD       | Media Presentation Description (Descrição de Apresentação de Mídia)      |
| MSE       | Media Source Extensions (Extensões de Fonte de Mídia)                    |
| NFV       | Network Function Virtualization (Virtualização de Funções de Rede)       |
| PoP       | Point of Presence (Ponto de Presença)                                    |
| QoE       | Quality of Experience (Qualidade de Experiência)                         |
| QoS       | Quality of Service (Qualidade de Serviço)                                |
| QP        | Questão de Pesquisa                                                      |
| QUIC      | Quick UDP Internet Connections (Conexões Rápidas de Internet UDP)        |
| RFC       | Request for Comments (Pedido de Comentários)                             |
| RL        | Reinforcement Learning (Aprendizado por Reforço)                         |
| RSL       | Revisão Sistemática da Literatura                                        |
| RTMP      | Real-Time Messaging Protocol (Protocolo de Mensagens em Tempo Real)      |
| RTT       | Round-Trip Time (Tempo de Ida e Volta)                                   |
| SAND      | Server and Network-Assisted DASH                                         |
| SDN       | Software-Defined Networking (Redes Definidas por Software)               |

| SRT    | Secure Reliable Transport (Transporte Confiável Seguro)              |
|--------|----------------------------------------------------------------------|
| SSL    | Secure Sockets Layer (Camada de Soquetes Seguros)                    |
| TCC    | Trabalho de Conclusão de Curso                                       |
| TCP    | Transmission Control Protocol (Protocolo de Controle de Transmissão) |
| TLS    | Transport Layer Security (Segurança da Camada de Transporte)         |
| UDP    | User Datagram Protocol (Protocolo de Datagrama de Usuário)           |
| VoD    | Video on Demand (Vídeo sob Demanda)                                  |
| VP9    | Video Processor 9                                                    |
| VVC    | Versatile Video Coding (Codificação de Vídeo Versátil)               |
| WebRTC | Web Real-Time Communication (Comunicação em Tempo Real na Web)       |
| WHIP   | WebRTC-HTTP Ingestion Protocol (Protocolo de Ingestão WebRTC-HTTP)   |
| Wi-Fi  | Wireless Fidelity (Fidelidade sem Fio)                               |

## SUMÁRIO

| 1 INTRODUÇÃO...........................................................................................................14              | 1 INTRODUÇÃO...........................................................................................................14                                                                                   |                                                                       |
|----------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------|
| 1.1                                                                                                                                    | Problema de pesquisa .......................................................................................15                                                                                              |                                                                       |
| 1.2                                                                                                                                    | Objetivos ............................................................................................................15                                                                                    |                                                                       |
| 1.2.1                                                                                                                                  | Fase 1 - TCC-I (Abordagem Exploratória):...................................................15                                                                                                               |                                                                       |
| 1.2.2                                                                                                                                  | Fase 2 - TCC-II (Abordagem Descritiva e Explicativa - Estudo de Caso):                                                                                                                                      | .16                                                                   |
| 1.3                                                                                                                                    | Metodologia .......................................................................................................17                                                                                       |                                                                       |
| 1.4                                                                                                                                    | Organização.......................................................................................................17                                                                                        |                                                                       |
| 2 SISTEMATIZAÇÃO E AVALIAÇÃO QUALITATIVA DA LITERATURA SOBRE ARQUITETURAS DE STREAMING..............................................19 | 2 SISTEMATIZAÇÃO E AVALIAÇÃO QUALITATIVA DA LITERATURA SOBRE ARQUITETURAS DE STREAMING..............................................19                                                                      |                                                                       |
| 2.1                                                                                                                                    | Etapa 1: Planejamento e Estratégia de Busca................................................20                                                                                                               |                                                                       |
| 2.2                                                                                                                                    | Etapa 2: Execução e Refinamento da Busca                                                                                                                                                                    | ..................................................21                  |
| 2.3                                                                                                                                    | Etapa 3: Seleção e Triagem dos Artigos                                                                                                                                                                      | .........................................................25           |
| 2.4                                                                                                                                    | Etapa 4: Leitura Completa e Avaliação da Qualidade..................................25                                                                                                                      |                                                                       |
| 2.5                                                                                                                                    | Etapa 5: Seleção Final, Extração e Síntese dos Dados ..................................27                                                                                                                   |                                                                       |
| 3 REFERENCIAL TEÓRICO .....................................................................................29                          | 3 REFERENCIAL TEÓRICO .....................................................................................29                                                                                               |                                                                       |
| 3.1                                                                                                                                    | Métricas de Qualidade......................................................................................29                                                                                               |                                                                       |
| 3.2                                                                                                                                    | Streaming de Vídeo...........................................................................................29                                                                                             |                                                                       |
| 3.3                                                                                                                                    | Tecnologias de Compressão de Vídeo..............................................................32                                                                                                          |                                                                       |
| 3.3.1                                                                                                                                  | Eficiência Energética na Codificação ..............................................................33                                                                                                       |                                                                       |
| 3.4                                                                                                                                    | Servidores ..........................................................................................................34                                                                                     |                                                                       |
| 3.4.1                                                                                                                                  | Servidor de Origem (Origin Server) ...............................................................34                                                                                                        |                                                                       |
| 3.4.2                                                                                                                                  | Servidores de Borda (Edge Servers)................................................................35                                                                                                        |                                                                       |
| 3.4.3                                                                                                                                  | Servidores de Empacotamento (Packaging Servers)                                                                                                                                                             | .....................................35                               |
| 3.4.4                                                                                                                                  | Tecnologias de Servidor HTTP........................................................................36                                                                                                      |                                                                       |
| 3.5                                                                                                                                    | CDN e Arquiteturas de Distribuição...............................................................37                                                                                                         |                                                                       |
| 3.6                                                                                                                                    | Arquiteturas de Streaming...............................................................................38                                                                                                  |                                                                       |
| 3.6.1                                                                                                                                  | Arquitetura Cliente-Servidor Tradicional......................................................38                                                                                                            |                                                                       |
| 3.6.2                                                                                                                                  | Arquitetura Baseada em CDN ( Multi-Tier )                                                                                                                                                                   | ....................................................38                |
| 3.6.3                                                                                                                                  | Arquitetura Híbrida Edge/Cloud....................................................................39                                                                                                        |                                                                       |
| 3.6.4                                                                                                                                  | Comparação de Arquiteturas de Grandes Plataformas................................40                                                                                                                         |                                                                       |
| 3.6.5                                                                                                                                  | Tendências Arquiteturais Emergentes............................................................41                                                                                                           |                                                                       |
| 3.7                                                                                                                                    | Análise das Fontes de Latência........................................................................41                                                                                                    |                                                                       |
| 3.7.1                                                                                                                                  | Latência de Preparação de Conteúdo                                                                                                                                                                          | .............................................................42       |
| 3.7.2                                                                                                                                  | Latência de Entrega de Conteúdo                                                                                                                                                                             | ...................................................................42 |
| 3.7.3                                                                                                                                  | Latência de Consumo de Conteúdo.................................................................42                                                                                                          |                                                                       |
| 3.8                                                                                                                                    | Protocolos de Streaming de Vídeo...................................................................43                                                                                                       |                                                                       |
| 3.8.1                                                                                                                                  | Media Contribution (Contribuição de Mídia)                                                                                                                                                                  | .................................................43                   |
| 3.8.2                                                                                                                                  | Media Ingest (Ingestão de Mídia) ....................................................................44                                                                                                     |                                                                       |
| 3.8.3                                                                                                                                  | Media Distribution (Distribuição de Mídia)                                                                                                                                                                  | ....................................................44                |
| 3.8.4                                                                                                                                  | Suporte de Rede e MEPG - Server and Network-Assisted DASH (MPEG-SAND)..................................................................................................45                                   |                                                                       |
| 3.8.5                                                                                                                                  | Edge Computing no Streaming........................................................................45                                                                                                       |                                                                       |
| 3.8.6                                                                                                                                  | Protocolo HTTP e sua Evolução no Streaming..............................................46                                                                                                                  |                                                                       |
| 3.9                                                                                                                                    | Players e Algoritmos de Adaptação.................................................................47                                                                                                        |                                                                       |
| 3.9.1                                                                                                                                  | Algoritmos ABR................................................................................................47                                                                                            |                                                                       |
| 3.9.2                                                                                                                                  | Controle de Velocidade de Reprodução ( Playback Speed Control )...............48                                                                                                                            |                                                                       |
| 3.9.3                                                                                                                                  | Considerações de Configuração.......................................................................49 Correlatos........................................................................................49 |                                                                       |
| 3.10                                                                                                                                   | Trabalhos                                                                                                                                                                                                   |                                                                       |

| 4 PROTÓTIPO ARQUITETURAL.............................................................................51               | 4 PROTÓTIPO ARQUITETURAL.............................................................................51                                                                                                                   |
|-----------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 4.1                                                                                                                   | Visão Geral da Arquitetura..............................................................................51                                                                                                                |
| 4.2                                                                                                                   | Requisitos da Arquitetura................................................................................51                                                                                                               |
| 4.2.1                                                                                                                 | Requisitos Funcionais (RF)..............................................................................52                                                                                                                |
| 4.2.2                                                                                                                 | Requisitos Não Funcionais (RNF) ...................................................................52                                                                                                                     |
| 4.3                                                                                                                   | Módulos...............................................................................53                                                                                                                                  |
| 4.3.1                                                                                                                 | Especificação dos Módulo de Ingestão...........................................................................................53                                                                                         |
| 4.3.2                                                                                                                 |                                                                                                                                                                                                                           |
| 4.3.2.1                                                                                                               | Módulo de Transcodificação ............................................................................53 Configuração da Bitrate Ladder......................................................................53          |
| 4.3.3 Módulo de                                                                                                       |                                                                                                                                                                                                                           |
| 4.3.4                                                                                                                 | Empacotamento.............................................................................55 ....................................................................................56                                       |
| 4.3.5                                                                                                                 | Módulo de Distribuição Módulo de Reprodução ....................................................................................58                                                                                        |
| 4.3.5.1 Instrumentação                                                                                                | para Coleta de Métricas .......................................................59                                                                                                                                         |
| 4.3.6                                                                                                                 | .....................................................................59                                                                                                                                                   |
| 4.3.7 Telemetria e                                                                                                    | Containerização e Orquestração Monitoramento............................................................................60                                                                                                |
| 4.4                                                                                                                   |                                                                                                                                                                                                                           |
| 4.5                                                                                                                   | Stack Tecnológica..............................................................................................61 Considerações Finais do Capítulo ...................................................................61  |
| 5 ESTUDO DE CASO...................................................................................................62 |                                                                                                                                                                                                                           |
| CONSIDERAÇÕES FINAIS .....................................................................................64          | CONSIDERAÇÕES FINAIS .....................................................................................64                                                                                                              |
| 6.1                                                                                                                   | Reflexão sobre os Objetivos..............................................................................65                                                                                                               |
| 6.1.1                                                                                                                 | Objetivo Geral...................................................................................................65                                                                                                       |
| 6.1.2                                                                                                                 | Objetivos Específicos ........................................................................................65                                                                                                          |
| 6.2 Reflexão sobre as                                                                                                 | Contribuições......................................................................66                                                                                                                                     |
| 6.2.1 Contribuição                                                                                                    | Metodológica..............................................................................67                                                                                                                              |
| 6.2.2 Contribuição                                                                                                    | Técnica........................................................................................67                                                                                                                         |
| 6.2.3 Contribuição Científica                                                                                         | ....................................................................................67                                                                                                                                    |
| 6.3 Reflexão sobre as                                                                                                 | Limitações ...........................................................................67                                                                                                                                  |
| 6.3.1 Escopo Limitado                                                                                                 | a VoD....................................................................................68                                                                                                                               |
| 6.3.2                                                                                                                 | Ambiente Controlado vs. Produção Real .......................................................68                                                                                                                           |
| 6.3.3 Conjunto Limitado                                                                                               | de Codecs ..........................................................................68                                                                                                                                    |
| 6.3.4 Métricas de                                                                                                     | QoE................................................................................................68 Cronograma.......................................................................................................69 |
| 6.4 6.5                                                                                                               | Trabalhos Futuros.............................................................................................70                                                                                                          |
| 6.5.1                                                                                                                 | Extensão para Live Streaming ..........................................................................70 Suporte a                                                                                                       |
| 6.5.2                                                                                                                 | Vídeos Imersivos e Volumétricos....................................................71                                                                                                                                     |
| 6.6                                                                                                                   |                                                                                                                                                                                                                           |
|                                                                                                                       | Conclusão Parcial..............................................................................................71                                                                                                         |

REFERÊNCIAS.............................................................................................................72