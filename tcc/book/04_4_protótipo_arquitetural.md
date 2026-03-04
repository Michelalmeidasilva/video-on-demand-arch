## CHAPTER 4: 4 PROTÓTIPO ARQUITETURAL

Este capítulo detalha o protótipo arquitetural desenvolvido neste trabalho. A solução proposta consolida as melhores práticas identificadas na revisão de literatura e nos trabalhos correlatos, materializando-se em uma plataforma experimental para avaliação de desempenho e QoE em streaming de vídeo. A arquitetura foi projetada para ser modular, escalável e baseada inteiramente em tecnologias de código aberto, permitindo a investigação sistemática dos parâmetros de transmissão.

## 4.1 Visão Geral da Arquitetura

A arquitetura proposta fundamenta-se no modelo de referência para sistemas HAS, alinhando-se às especificações MPEG-DASH e HLS. A estrutura do sistema é composta por cinco módulos funcionais interconectados, conforme ilustrado na Figura 3.

O fluxo de processamento inicia-se no Módulo de Ingestão, que recebe o conteúdo bruto. Em seguida, o Módulo de Transcodificação processa o vídeo, gerando múltiplas representações de qualidade bitrate ladder . OMódulode Empacotamento fragmenta essas representações e gera os manifestos de reprodução. A entrega do conteúdo é realizada pelo Módulo de Distribuição, que atua como servidor de origem e cache. Por fim, o Módulo de Reprodução executa a lógica de adaptação no cliente e coleta métricas de QoE.

Figura 3 - Arquitetura Geral do Sistema de Streaming Proposto

![Image](/Users/user/workspace-personal/video-on-demand-arch/tcc/book/images/image_000002_d897d704f65ba2d56007d8c69dda7aa0b208caa4aece786f1c7e1512d9d31ecb.png)

Fonte: Elaborado pelo autor.

## 4.2 Requisitos da Arquitetura

A definição dos requisitos norteou-se pela necessidade de criar um ambiente controlado e instrumentado para a validação das hipóteses de pesquisa.

## 4.2.1 Requisitos Funcionais (RF)

- RF01 - Ingestão Multi-formato: O sistema deve aceitar arquivos de vídeo em contêineres padrão (MP4, MKV, MOV) para processamento em lote.
- RF02 - Transcodificação Multi-codec: O sistema deve gerar representações de vídeo utilizando os codecs H.264, H.265 e AV1, permitindo a comparação direta de eficiência.
- RF03 - Empacotamento CMAF: O sistema deve utilizar o formato CMAF para garantir compatibilidade simultânea com DASH e HLS com baixa redundância de armazenamento.
- RF04 - Distribuição Otimizada: Oservidor deve suportar conexões HTTP/2 e HTTP/3 (QUIC) e implementar políticas de cache configuráveis.
- RF05 - Reprodução Instrumentada: O player deve adaptar a qualidade do vídeo dinamicamente e registrar métricas de QoE (startup time, rebuffering, bitrate médio) em tempo real.
- RF06 - Coleta de Telemetria: O sistema deve centralizar logs e métricas de desempenho dos servidores e dos clientes para análise posterior.

## 4.2.2 Requisitos Não Funcionais (RNF)

- RNF01- Código Aberto: Aarquitetura deve utilizar exclusivamente software open source para garantir a reprodutibilidade e a ausência de custos de licenciamento.
- RNF02 -Modularidade e Isolamento: Os componentes devem ser desacoplados e executados em contêineres isolados, facilitando a manutenção e a substituição de módulos.
- RNF03 - Portabilidade: O sistema deve ser agnóstico à infraestrutura subjacente, podendo ser implantado em ambientes locais ou em nuvem pública via orquestração de contêineres.
- RNF04 - Configurabilidade Experimental: Parâmetros críticos (GOP size, duração de segmento, algoritmo ABR) devem ser expostos via configuração para permitir a variação de cenários de teste.

## 4.3 Especificação dos Módulos

Esta seção detalha as decisões de implementação e as configurações adotadas para cada componente da arquitetura.

## 4.3.1 Módulo de Ingestão

O módulo de ingestão é configurado para operar em modo de arquivo. Implementou-se um gatilho que aciona automaticamente o pipeline de processamento ao detectar novos arquivos, conforme esquematizado na Figura 4.

Figura 4 - Módulo de Ingestão

![Image](/Users/user/workspace-personal/video-on-demand-arch/tcc/book/images/image_000003_7bbb2ba3e5700089217ab8b0547eaf48656dbe0020d98a65eeed96a231b2b821.png)

Fonte: Elaborado pelo autor.

## 4.3.2 Módulo de Transcodificação

Para a etapa de transcodificação, ilustrada na Figura 5, adotou-se o FFmpeg devido à sua flexibilidade e suporte aos codecs alvo deste estudo. Diferente de soluções comerciais 'caixa-preta', o FFmpeg permite o controle preciso sobre os parâmetros de codificação, essencial para a análise científica.

## 4.3.2.1 Configuração da Bitrate Ladder

A bitrate ladder foi definida com base nas recomendações da Apple e nos padrões observados em Suman, Moon e Choi (2022). A configuração, apresentada na Tabela 5, busca cobrir um amplo espectro de condições de rede, desde conexões móveis instáveis até banda larga de alta velocidade.

Figura 5 - Módulo de Transcodificação

![Image](/Users/user/workspace-personal/video-on-demand-arch/tcc/book/images/image_000004_d429cc2ce66cecc91d9e0724c821981b5e7f11f3dfa2bf7f20b6f94991a92a57.png)

Fonte: Elaborado pelo autor.

Tabela 5 - Bitrate Ladder Proposta para o Protótipo

| Resolução         | Bitrate Vídeo | Bitrate Áudio | Uso Típico         |
| ----------------- | ------------- | ------------- | ------------------ |
| 360p (640x360)    | 800 kbps      | 128 kbps      | Redes 3G/4G lentas |
| 480p (854x480)    | 1400 kbps     | 128 kbps      | Conexões limitadas |
| 720p (1280x720)   | 2800 kbps     | 192 kbps      | HD padrão          |
| 1080p (1920x1080) | 5000 kbps     | 192 kbps      | Full HD            |
| 1440p (2560x1440) | 8000 kbps     | 256 kbps      | 2K (opcional)      |
| 2160p (3840x2160) | 16000 kbps    | 256 kbps      | 4K UHD             |

Fonte: Adaptado de Apple HLS Authoring Specification.

Essa configuração será parametrizável, permitindo ajustes experimentais para avaliar o impacto de diferentes granularidades de adaptação na QoE.

## 4.3.3 Módulo de Empacotamento

O processo de empacotamento, demonstrado na Figura 6, utiliza o Shaka Packager para gerar segmentos compatíveis com o padrão CMAF. Esta escolha técnica alinha-se à tendência de convergência de formatos discutida no Referencial Teórico, eliminando a necessidade de duplicar o armazenamento para suportar DASH e HLS separadamente.

Figura 6 - Módulo de Empacotamento

![Image](/Users/user/workspace-personal/video-on-demand-arch/tcc/book/images/image_000005_59deaee0b70d0bc55ed552a3289166d5479b5bb9f154f548e1c92df74a689fc3.png)

Fonte: Elaborado pelo autor.

## As configurações aplicadas incluem:

- Segment Duration: Fixado em 4 segundos, um valor que oferece um compromisso equilibrado entre eficiência de codificação e latência de início, conforme sugerido por Bentaleb et al. (2025).
- Manifest Generation: Geração simultânea de arquivos .mpd para o protocolo (DASH) e .m3u8 para o protocolo HLS, referenciando os mesmos arquivos de mídia .m4s .

## 4.3.4 Módulo de Distribuição

O servidor Nginx foi selecionado como o componente de distribuição devido à sua arquitetura orientada a eventos e alta performance. A topologia deste módulo pode ser observada na Figura 7. A configuração do servidor foi otimizada para streaming

de mídia, incluindo:

Figura 7 - Módulo de Distribuição

![Image](/Users/user/workspace-personal/video-on-demand-arch/tcc/book/images/image_000006_f0d90947a0a4b89940774554998d123b4445a9229ff19b7287606b8d490ac88d.png)

Fonte: Elaborado pelo autor.

- CORS: Habilitado para permitir o acesso aos recursos por players hospedados em diferentes domínios.
- Cache-Control: Definição de cabeçalhos de expiração curta para manifestos (garantindo atualizações frequentes em cenários live) e longa para segmentos de mídia (maximizando o cacheability).
- Protocolos: Habilitação de HTTP/2 e suporte experimental a HTTP/3 (QUIC) para avaliação de desempenho em redes com perda de pacotes.

Para simular uma topologia de CDN, o projeto prevê a instanciação de múltiplos contêineres Nginx configurados como Edge Servers e Origin Servers , permitindo testar cenários de cache hierárquico.

## 4.3.5 Módulo de Reprodução

O módulo de reprodução, detalhado na Figura 8, é executado no navegador web do usuário e é responsável por orquestrar a sessão de streaming: baixar o manifesto, estimar a largura de banda disponível, selecionar a representação apropriada e solicitar os segmentos de vídeo. Adicionalmente, este módulo é instrumentado para coletar métricas de QoE em tempo real.

Figura 8 - Módulo de Reprodução

![Image](/Users/user/workspace-personal/video-on-demand-arch/tcc/book/images/image_000007_be971569238bb931424c46cd7f0a816f0a3633e998523645381fdd6fe0766a81.png)

Fonte: Elaborado pelo autor.

Para a implementação do player, foram consideradas as seguintes bibliotecas de código aberto:

- dash.js: Implementação de referência do padrão MPEG-DASH, mantida pela DASH Industry Forum. Oferece suporte a múltiplos algoritmos ABR e é altamente configurável.
- hls.js: Biblioteca JavaScript que viabiliza a reprodução de HLS em navegadores através da API Media Source Extensions (MSE). É amplamente utilizada e possui excelente compatibilidade.
- Shaka Player: Player desenvolvido pelo Google, que suporta tanto DASH quanto HLS, além de oferecer integração nativa com sistemas de Digital Rights Management (DRM).

Optou-se pelo dash.js como player principal, devido à sua modularidade e à facilidade de integração de algoritmos ABR customizados. Para garantir a compatibilidade com HLS, foi planejada uma interface de alternância que permita ao usuário selecionar o protocolo de streaming desejado.

## 4.3.5.1 Instrumentação para Coleta de Métricas

O player foi projetado para ser instrumentado para coletar as seguintes métricas de QoE, que serão enviadas periodicamente a um servidor de telemetria:

- Startup Time: Tempo decorrido entre o clique no botão de reprodução e o início efetivo da exibição do vídeo.
- Rebuffering Events: Número, duração e instantes temporais de ocorrência de eventos de parada para carregamento ( stalling ).
- Bitrate Médio e Oscilações: Taxa de bits média da sessão e frequência de mudanças de qualidade.
- Nível do Buffer: Ocupação do buffer de reprodução ao longo do tempo.
- Throughput Estimado: Largura de banda estimada pelo algoritmo ABR.
- Quadros Descartados ( Dropped Frames ): Indicador de sobrecarga de decodificação.

## 4.3.6 Containerização e Orquestração

Para garantir a reprodutibilidade dos experimentos e facilitar o deployment em diferentes ambientes, toda a arquitetura será containerizada utilizando Docker. Cada módulo será encapsulado em um contêiner independente, permitindo o isolamento de dependências e a escalabilidade horizontal.

A orquestração dos contêineres será realizada através do Docker Compose para ambientes de desenvolvimento e teste local. Para cenários de maior escala, planeja-se a migração para Kubernetes, que oferece recursos avançados de balanceamento de carga, auto-scaling e tolerância a falhas.

## 4.3.7 Telemetria e Monitoramento

O protótipo incorporará um servidor de monitoramento, cujas interações são apresentadas na Figura 9, onde os dados serão coletados através do banco de dados e visualizados em dashboards. O servidor será implementado através do Caddy.

Figura 9 - Módulo de Monitoramento

![Image](/Users/user/workspace-personal/video-on-demand-arch/tcc/book/images/image_000008_a857a596640693db125cc312df27bee18ce86c9c2cd533d9e447c700d4ff348a.png)

Fonte: Elaborado pelo autor.

- Métricas de Servidor: Utilização de CPU, memória, disco e rede.
- Métricas de Aplicação: Tempo de transcodificação, taxa de requisições HTTP, latência de resposta e taxa de cache hit/miss.
- Logs Centralizados: Agregação de logs de todos os componentes.
- Telemetria do Cliente: Conforme descrito anteriormente, o player enviará métricas de QoE para um endpoint dedicado.

Aintegração dessas ferramentas permitirá a triangulação de dados entre as métricas de servidor (lado da oferta) e as métricas de QoE (lado da demanda), viabilizando a análise aprofundada das relações de causa e efeito entre os parâmetros configurados e a experiência percebida pelo usuário.

## 4.4 Stack Tecnológica

A Tabela 6 consolida todas as tecnologias selecionadas para a implementação do protótipo.

Tabela 6 - Stack Tecnológica do Protótipo

| Módulo                         | Tecnologia     |
| ------------------------------ | -------------- |
| Transcodificação               | FFmpeg         |
| Empacotamento                  | Shaka Packager |
| Distribuição                   | Nginx          |
| Reprodução                     | dash.js        |
| Monitoramento e Telemetria     | Caddy          |
| Containerização e Orquestração | Docker Compose |

Fonte: Próprio autor.

## 4.5 Considerações Finais do Capítulo

O protótipo arquitetural apresentado traduz os conceitos teóricos e as análises de trabalhos correlatos em uma implementação concreta e funcional. A escolha criteriosa de ferramentas open source e a configuração modular do sistema estabelecem uma base sólida para a execução dos experimentos de avaliação de desempenho e QoE.