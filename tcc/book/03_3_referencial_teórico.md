## CHAPTER 3: 3 REFERENCIAL TEÓRICO

Este capítulo estabelece os fundamentos teóricos essenciais para a compreensão aprofundada deste trabalho. A discussão abrange desde os conceitos fundamentais de streaming de vídeo e suas arquiteturas subjacentes até os protocolos de comunicação, tecnologias de compressão ( codecs ) e métricas de avaliação de qualidade. A fundamentação teórica aqui apresentada é alicerçada na RSL conduzida previamente, integrando as contribuições mais relevantes e atuais do estado da arte identificadas na metodologia de pesquisa.

## 3.1 Métricas de Qualidade

No contexto de Streaming de Vídeo, Peroni e Gorinsky (2025) definem as diferenças fundamentais entre as métricas de qualidade:

QoE : Uma medida subjetiva que captura o quão satisfeito um usuário está com um serviço, baseada em percepções e experiências individuais. Ela avalia fatores que contribuem para o julgamento pessoal do usuário. Ao contrário de métricas objetivas que focam em parâmetros técnicos, a QoE enfatiza a perspectiva humana. QoS (Qualidade de Serviço) ou serviço, focando em fatores mensuráveis como largura de banda, latência, e perda de pacotes. Ao contrário da QoE, que é subjetiva,

: Uma medida subjetiva do desempenho de uma rede jitter a QoS quantifica o desempenho técnico do sistema, garantindo que esses parâmetros atendam a limites predefinidos (PERONI; GORINSKY, 2025, tradução nossa).

## 3.2 Streaming de Vídeo

O streaming de vídeo consolidou-se como o paradigma dominante para o consumo de conteúdo multimídia na Internet, transformando radicalmente a indústria do entretenimento e da comunicação. Diferentemente do método tradicional de download , que exige a transferência completa do arquivo para o dispositivo local antes que a reprodução possa ser iniciada, a tecnologia de streaming permite que o conteúdo seja consumido de forma contínua e concomitante à sua transferência. Laghari et al. (2023) ressaltam que o ecossistema de streaming

evoluiu significativamente para suportar uma vasta e diversificada gama de aplicações, que transcendem o entretenimento e alcançam setores críticos como educação a distância, telemedicina e vigilância, demandando, por conseguinte, infraestruturas de rede cada vez mais robustas, inteligentes e adaptáveis.

Figura 2 - Transmissão de dados entre cliente e servidor

![Image](/Users/user/workspace-personal/video-on-demand-arch/tcc/book/images/image_000001_fdfb00660ccb9473fb2959bdd78752001aeae7e66e904c8661bc3c472a46ba75.png)

Fonte: Elaborado pelo autor.

Formalmente, o streaming de vídeo pode ser definido como a transmissão contínua e sequencial de dados de mídia (incluindo áudio, vídeo e metadados associados) de um servidor de origem para um cliente. A Figura 2 ilustra de forma resumida esse processo de transmissão sequencial de pacotes contendo os diferentes tipos de dados, viabilizando o consumo simultâneo pelo usuário final. Em contraste com o modelo ' download-and-play ', o streaming impõe uma restrição temporal rigorosa: a taxa de transmissão deve corresponder, de forma aproximada ou exata, à taxa de consumo da mídia. Essa sincronização é vital para garantir uma experiência de reprodução fluida e ininterrupta, livre de pausas indesejadas para o carregamento de dados ( rebuffering ) (BENTALEB et al., 2025).

Genericamente o conceito de Streaming pode ser categorizado em duas modalidades principais, cada uma regida por requisitos técnicos e operacionais distintos:

- VoD: Esta modalidade caracteriza-se pelo acesso sob demanda a conteúdo multimídia previamente gravado e armazenado em servidores ou bibliotecas de conteúdo. O usuário detém controle total sobre a sessão de reprodução, podendo iniciar, pausar, avançar ou retroceder o vídeo a qualquer momento. No VoD, a latência de início não é um requisito estritamente crítico, o que permite aos players utilizarem buffers de reprodução mais extensos. Essa estratégia de buffering ajuda a mitigar variações na largura de banda da rede, garantindo a estabilidade e a alta qualidade da imagem durante a exibição (SUMAN; MOON; CHOI, 2022).
- Live Streaming : Refere-se à transmissão de eventos capturados e processados

emtempo real. A latência - o atraso entre a captura da imagem e sua exibição na tela do espectador - torna-se um requisito crítico e determinante para a QoE. Conforme a classificação estabelecida por Bentaleb et al. (2025), o Live Streaming depende intrinsecamente da latência para determinar a Qualidade da Experiência (QoE). Os autores categorizam os cenários nas seguintes faixas de operação, considerando suas respectivas aplicações e requisitos técnicos:

- Alta Latência ( &gt; 45s): Caracteriza-se por fluxos unidirecionais voltados para grandes audiências, onde o imediatismo é menos crítico que a escalabilidade e a robustez do serviço oferecido. Prioriza-se a qualidade de imagem e a estabilidade da conexão.
- Latência Típica (10-45s): Representa o padrão de mercado para a maioria dos serviços Over-The-Top (OTT) convencionais baseados em protocolos de streaming adaptativo HTTP (HAS), como DASH e HLS. Frequentemente, essa faixa é utilizada como um estado de contingência ( fallback ) quando componentes da entrega de mídia não suportam baixa latência.
- Baixa Latência (1-10s): Essencial para proporcionar uma experiência de usuário equiparável à da televisão tradicional ( broadcast ), buscando mitigar o 'efeito spoiler '. Os principais exemplos de aplicação incluem transmissões de esportes premium , notícias financeiras, eSports e experiências de segunda tela ( second-screen ), onde o evento é consumido simultaneamente em dispositivos diferentes.
- Ultra-Baixa Latência ( &lt; 1s): Fundamental para garantir a integridade de interações em tempo real. Esta categoria é impulsionada por experiências interativas como comentários ao vivo, apostas esportivas ( in-game wagering ), jogos de azar online e leilões virtuais. Nesta escala, a latência do vídeo compete com as variações naturais da rede (como bufferbloat ), exigindo controle rigoroso.
- Tempo Quase Real (milissegundos): Faixa de latência na ordem de dezenas até 100 milissegundos, sendo um requisito obrigatório para comunicação síncrona e sistemas que exigem feedback de controle imediato. As aplicações englobam videoconferências, cirurgias robóticas, cloud gaming , metaverso e o controle remoto de plataformas

de hardware , como drones e veículos autônomos.

## 3.3 Tecnologias de Compressão de Vídeo

A compressão de vídeo é um processo fundamental que visa reduzir a quantidade de dados necessários para representar digitalmente um sinal de vídeo, otimizando tanto o armazenamento quanto a eficiência da transmissão. Este processo baseia-se na exploração e eliminação de redundâncias inerentes ao sinal de vídeo: redundâncias espaciais (dentro do mesmo quadro ou intra-frame ) e temporais (entre quadros sucessivos ou inter-frame ). Além disso, técnicas de compressão com perdas removem informações visuais que são irrelevantes ou imperceptíveis ao sistema visual humano, permitindo taxas de compressão significativamente maiores (MOINA-RIVERA et al., 2024).

Em sua revisão sobre os desafios da codificação de vídeo em nuvem, Moina-Rivera et al. (2024) destacam a necessidade premente de equilibrar a eficiência de compressão com a complexidade computacional. O cenário atual de codecs é dominado pelas seguintes tecnologias:

- H.264: O h.264, ou Advanced Video Coding (AVC), é um padrão maduro e amplamente compatível com a vasta maioria dos dispositivos legados e modernos. É eficiente para resoluções até Full HD e continua sendo a base para muitos serviços de streaming devido à sua baixa complexidade de decodificação e amplo suporte de hardware .
- H.265: Sucessor direto do H.264, o H.265, ou High Efficiency Video Coding (HEVC), oferece uma redução de aproximadamente 50% na taxa de bits para a mesma qualidade perceptual. Essa eficiência é crucial para viabilizar transmissões em resoluções 4K e com High Dynamic Range (HDR). Entretanto, o HEVC impõe uma complexidade computacional significativamente maior e enfrenta barreiras de adoção devido a custos de licenciamento complexos (MOINA-RIVERA et al., 2024).
- H.266: Representando a fronteira tecnológica, o H.266, ou também chamado por Versatile Video Coding(VVC), é projetado para suportar as demandas futuras de resoluções 8K, 16K e vídeos imersivos de 360 graus, sendo uma peça-chave para futuras aplicações em redes 6G e no metaverso (ALSADER;

## BARAKABITZE; MKWAWA, 2025).

- AV1: Desenvolvido pela Alliance for Open Media, o AV1 é um codec de código aberto e livre de royalties. Ele supera o H.265 em eficiência de compressão (cerca de 30% superior), mas exige um poder de processamento consideravelmente maior para a codificação. Isso ainda limita sua adoção massiva em cenários de transmissão ao vivo de baixa latência, onde o tempo de codificação é crítico (MOINA-RIVERA et al., 2024).
- Video Processor 9 (VP9): O VP9 é a alternativa de código aberto e livre de royalties ao H.265, desenvolvido pelo Google como sucessor do VP8. Lançado em 2013, ganhou ampla adoção devido à sua integração nativa com o YouTube e o sistema operacional Android. Segundo Moina-Rivera et al. (2024), foi projetado para reduzir a taxa de bits em 50% em comparação ao seu antecessor, mantendo a mesma qualidade visual, e competindo diretamente com a eficiência de compressão do padrão HEVC. Embora apresente maior complexidade computacional que o H.264, sua natureza aberta o torna uma escolha estratégica para reduzir custos de licenciamento em grandes escalas.

A escolha de um codec envolve um compromisso estratégico ( trade-off ) entre três pilares: eficiência de compressão ( bitrate ), qualidade visual e complexidade computacional. Codecs avançados como AV1 e VVC são vitais para economizar largura de banda em redes congestionadas e reduzir custos de CDN. No entanto, o aumento exponencial na complexidade algorítmica exige hardware de codificação mais robusto e resulta em maior consumo de energia nos dispositivos de reprodução, fatores que impactam diretamente a escalabilidade do serviço.

## 3.3.1 Eficiência Energética na Codificação

A sustentabilidade tornou-se uma preocupação central na evolução dos codecs . Embora o VVC ofereça ganhos impressionantes de compressão, sua complexidade computacional pode ser até oito vezes superior à do HEVC, acarretando um aumento substancial no consumo energético tanto nos data centers de codificação quanto nos dispositivos finais de decodificação, em contra partida, A V1 oferece um melhor tradeoff entre a eficiência na codificação e o gasto energético comparado ao AVC, HEVC, VP9, and VVC (TIMMERER et al., 2025).

## 3.4 Servidores

Os servidores constituem a espinha dorsal da infraestrutura de streaming , sendo responsáveis pelo armazenamento, processamento e entrega do conteúdo de vídeo. A escolha e configuração adequadas dos servidores impactam diretamente a escalabilidade, a latência e o custo operacional do sistema. Esta seção detalha os principais tipos de servidores empregados em arquiteturas de streaming modernas e as tecnologias de software mais utilizadas.

## 3.4.1 Servidor de Origem (Origin Server)

O servidor de origem é o repositório autoritativo do conteúdo de vídeo. Suas responsabilidades principais incluem:

- Armazenamento Persistente: Manutenção de todos os arquivos de vídeo originais ( mezzanine files ) e das representações transcodificadas. Utiliza sistemas de armazenamento de alta capacidade e redundância, como o Hadoop Distributed File System (MOINA-RIVERA et al., 2024). Também utiliza-se serviços de object storage em nuvem (Amazon S3, Google Cloud Storage).
- Processamento de Conteúdo: Execução de tarefas computacionalmente intensivas, como transcodificação, empacotamento e geração de miniaturas ( thumbnails ). Requer hardware com alta capacidade de processamento, preferencialmente com aceleração por GPU para codecs modernos.
- Ingestão de Novos Conteúdos: Recepção e validação de uploads de vídeo, seja através da interface web ou da Application Programming Interface (API).
- Fonte para CDN: Atua como a fonte primária de dados para os servidores de cache da CDN. Implementa políticas de invalidação de cache para garantir que atualizações de conteúdo sejam propagadas corretamente.

Devido à sua criticidade, servidores de origem são tipicamente implantados em data centers de alta disponibilidade, com redundância geográfica e backups regulares.

## 3.4.2 Servidores de Borda (Edge Servers)

Os servidores de borda são os pontos de contato direto com os usuários finais, posicionados estrategicamente em localizações geográficas distribuídas para minimizar a latência de rede. Suas funções principais são:

- Cache de Conteúdo: Armazenamento temporário dos segmentos de vídeo mais populares ou recentemente solicitados. Implementam algoritmos de substituição de cache para otimizar a taxa de acerto ( hit rate ).
- Entrega de Baixa Latência: Servir conteúdo com o menor RTT possível, aproveitando a proximidade física com o cliente.
- Balanceamento de Carga: Distribuição de requisições entre múltiplos servidores de borda em um mesmo Point of Presence para evitar sobrecarga.
- Terminação de Conexões Seguras: Gerenciamento de certificados TLS/Secure Sockets Layer (SSL) e terminação de conexões Hypertext Transfer Protocol Secure (HTTPS), reduzindo a overhead de criptografia no servidor de origem.

Em arquiteturas modernas baseadas em Edge Computing , esses servidores também executam lógica de aplicação, como transcodificação just-in-time e inserção de anúncios.

## 3.4.3 Servidores de Empacotamento (Packaging Servers)

Servidores dedicados ao empacotamento dinâmico ou just-in-time são uma evolução recente que permite maior flexibilidade e eficiência de armazenamento. Suas responsabilidades incluem:

- Empacotamento Sob Demanda: Geração de segmentos DASH ou HLS a partir de arquivos Common Media Application Format (CMAF) no momento da requisição, eliminando a necessidade de armazenar múltiplas versões pré-empacotadas.
- Geração de Manifestos Dinâmicos: Criação de arquivos Media Presentation Description (MPD) ou M3U8 personalizados para cada sessão de usuário, permitindo inserção de anúncios, restrições geográficas ou seleção de CDN.

- Suporte Multi-Protocolo: Servir o mesmo conteúdo em diferentes formatos (DASH, HLS, Smooth Streaming) a partir de uma única fonte, reduzindo redundância de armazenamento.

Ferramentas como o AWS Elemental MediaPackage (Amazon Web Services, 2025) e o Unified Streaming Platform (Unified Streaming, 2025) são exemplos de soluções comerciais. No ecossistema de código aberto, o Shaka Packager (Shaka Project, 2025) pode ser configurado para empacotamento dinâmico.

## 3.4.4 Tecnologias de Servidor HTTP

Aescolha do software de servidor HTTP é crítica para o desempenho do sistema de streaming . As opções mais utilizadas incluem:

- Nginx: O Nginx (NGINX, 2025) é o servidor HTTP mais popular para streaming de vídeo, devido ao seu modelo de processamento assíncrono e orientado a eventos, que permite gerenciar dezenas de milhares de conexões simultâneas com baixo consumo de recursos. Características relevantes para streaming :
- Módulo de Streaming : O módulo ngx\_http\_mp4\_module permite pseudostreaming de arquivos MP4, enquanto o ngx\_http\_hls\_module oferece suporte nativo a HLS.
- Cache Eficiente: Sistema de cache em disco altamente otimizado, com suporte a cache hierárquico e purga seletiva.
- Balanceamento de Carga: Capacidade nativa de distribuir requisições entre múltiplos servidores de backend ( upstream ).
- Suporte HTTP/2 e HTTP/3: Implementação completa de protocolos modernos, incluindo QUIC experimental.
- Apache HTTP Server: Embora menos eficiente que o Nginx para servir arquivos estáticos, o Apache (The Apache Software Foundation, 2025) continua sendo uma opção viável, especialmente quando integrado com módulos de processamento dinâmico. O módulo mod\_h264\_streaming adiciona capacidades de pseudostreaming para arquivos H.264.
- Caddy: O Caddy (CADDY, 2025) é um servidor HTTP moderno, escrito

- em Go, que se destaca pela simplicidade de configuração e pela obtenção automática de certificados TLS via Let's Encrypt. Embora menos maduro que Nginx para cenários de alta escala, é uma excelente opção para prototipagem e ambientes de desenvolvimento.
- LiteSpeed: O LiteSpeed (LiteSpeed Technologies, 2025) é um servidor HTTP comercial (com versão open-source limitada) que oferece desempenho superior ao Nginx em alguns benchmarks , especialmente para conteúdo dinâmico. Possui suporte nativo a QUIC e HTTP/3.

## 3.5 CDN e Arquiteturas de Distribuição

Uma CDN é uma infraestrutura de rede geograficamente distribuída, composta por servidores proxy e data centers . Seu objetivo primordial é assegurar alta disponibilidade e desempenho, aproximando fisicamente o conteúdo dos usuários finais. No contexto de streaming , a CDN atua como um cache distribuído, armazenando segmentos de vídeo em servidores de borda ( Edge Servers ). Isso reduz drasticamente a latência de rede (RTT) e alivia a carga no servidor de origem, prevenindo gargalos. Grandes provedores globais como Akamai, Cloudflare, Amazon CloudFront e Fastly dominam este setor, oferecendo otimizações específicas para a entrega de vídeo ao vivo e sob demanda.

Uma evolução recente e significativa é o conceito de Content Steering , que permite o gerenciamento dinâmico e granular do tráfego entre múltiplas CDNs. Rodrigues-Filho et al. (2024) exploram o uso do computing continuum para suportar o content steering , permitindo que provedores de conteúdo alternem entre diferentes CDNs ou servidores de borda em tempo real para otimizar a entrega com base em custo e desempenho. Farahani et al. (2023) propõem o CP-Steering, uma solução ciente de protocolo e CDN, que alavanca a infraestrutura de borda para refinar a adaptação do streaming .

As arquiteturas de streaming modernas estão transitando de modelos puramente centralizados na nuvem para abordagens híbridas e descentralizadas que exploram a borda da rede. Barakabitze e Hines (2022) discutem como as tecnologias de SDN e NFV permitem uma gestão mais flexível, programável e eficiente dos fluxos de vídeo. O uso de Inteligência Artificial para gerenciar esses fluxos massivos de dados é uma tendência crescente, permitindo otimizações proativas baseadas na predição

de tráfego e no comportamento do usuário.

## 3.6 Arquiteturas de Streaming

A arquitetura de um sistema de streaming de vídeo define a organização estrutural dos componentes, o fluxo de dados entre eles e as estratégias de distribuição empregadas para entregar conteúdo a milhões de usuários simultâneos com alta disponibilidade e qualidade. A evolução das arquiteturas de streaming reflete a busca contínua por soluções que equilibrem escalabilidade, custo operacional, latência e qualidade de experiência.

## 3.6.1 Arquitetura Cliente-Servidor Tradicional

A arquitetura mais simples consiste em um modelo cliente-servidor direto, onde um servidor central armazena e transmite o conteúdo diretamente aos clientes que solicitam. Embora conceitualmente simples, essa abordagem apresenta limitações críticas de escalabilidade. O servidor central torna-se rapidamente um gargalo quando o número de clientes simultâneos cresce, e a latência de rede aumenta proporcionalmente à distância geográfica entre servidor e cliente.

Este modelo é viável apenas para aplicações de pequena escala, como streaming corporativo interno ou serviços educacionais com audiência limitada. Para serviços de larga escala, arquiteturas distribuídas são mandatórias.

## 3.6.2 Arquitetura Baseada em CDN ( Multi-Tier )

A arquitetura baseada em CDN é o padrão para serviços de streaming em escala global. Neste modelo, o conteúdo é replicado e distribuído através de uma rede hierárquica de servidores geograficamente dispersos, aproximando fisicamente os dados dos usuários finais.

A hierarquia típica de uma CDN para streaming é composta por três camadas principais:

- Servidor de Origem (Origin Server): Armazena a versão autoritativa do

- conteúdo. É responsável pela ingestão de novos vídeos, transcodificação e empacotamento inicial. Geralmente localizado em data centers centralizados com alta capacidade de processamento e armazenamento.
- Servidores Regionais (Mid-Tier): Camada intermediária que agrega o tráfego de múltiplos servidores de borda. Atua como cache secundário, reduzindo a carga no servidor de origem e melhorando a eficiência de distribuição em regiões geográficas amplas.
- Servidores de Borda (Edge Servers): Posicionados estrategicamente próximos aos usuários finais, em pontos de presença (PoPs) distribuídos globalmente. São responsáveis pela entrega final do conteúdo, minimizando a latência de rede (RTT) e maximizando a taxa de transferência percebida pelo cliente.

O funcionamento baseia-se em políticas de cache inteligentes. Quando um cliente solicita um segmento de vídeo, a requisição é direcionada ao servidor de borda mais próximo. Se o conteúdo estiver em cache ( cache hit ), é servido imediatamente. Caso contrário ( cache miss ), o servidor de borda busca o conteúdo no servidor regional ou, em última instância, no servidor de origem, armazenando-o localmente para requisições futuras.

## 3.6.3 Arquitetura Híbrida Edge/Cloud

Aarquitetura híbrida representa a evolução mais recente, combinando a distribuição geográfica das CDNs tradicionais com capacidades computacionais avançadas nos nós de borda ( Edge Computing ). Diferentemente das CDNs puramente baseadas em cache , os servidores de borda nesta arquitetura são capazes de executar processamento computacional intensivo.

Funcionalidades habilitadas pelo Edge Computing incluem:

- Transcodificação Just-in-Time : Geração de representações de vídeo sob demanda, adaptadas dinamicamente às características do dispositivo do usuário e às condições de rede, sem a necessidade de pré-processar todas as combinações possíveis no servidor de origem.
- Empacotamento Dinâmico: Conversão em tempo real entre diferentes formatos de streaming (DASH, HLS) a partir de um único conjunto de

arquivos de origem, reduzindo requisitos de armazenamento.

- Inserção de Anúncios Personalizada ( Server-Side Ad Insertion ): Integração de anúncios direcionados diretamente no fluxo de vídeo no servidor de borda, tornando-os indistinguíveis do conteúdo principal e resistentes a bloqueadores de anúncios.
- Otimização de QoE Assistida pela Rede: Implementação de lógica de seleção de bitrate no servidor ( Server-Side ABR ) ou fornecimento de informações de rede ao cliente através do padrão MPEG-SAND, melhorando a tomada de decisão do algoritmo ABR.

## 3.6.4 Comparação de Arquiteturas de Grandes Plataformas

Suman, Moon e Choi (2022) realizaram uma análise comparativa detalhada das estratégias arquiteturais empregadas pelas três maiores plataformas de streaming : Netflix, Amazon Prime Video e YouTube. Embora todas utilizem CDNs como base, suas abordagens apresentam diferenças significativas:

- Netflix: Opera uma arquitetura híbrida proprietária chamada Open Connect, incluindo servidores de borda desenvolvidos pela plataforma, instalados diretamente nos data centers de ISPs parceiros. Esta estratégia de 'CDN embarcada' reduz drasticamente os custos de trânsito de dados e melhora a QoE ao eliminar múltiplos saltos de rede. Utiliza transcodificação adaptativa por título ( Per-Title Encoding ), otimizando individualmente os parâmetros de codificação para cada conteúdo. O codec predominante é o H.264/AVC para compatibilidade universal, com adoção crescente de HEVC para conteúdos 4K e AV1 para dispositivos compatíveis. O protocolo de distribuição é baseado em DASH customizado.
- Amazon Prime Video: Aproveita a infraestrutura global da Amazon Web Services (AWS), particularmente o serviço CloudFront CDN. Essa integração vertical permite otimizações profundas e escalabilidade elástica. Utiliza predominantemente HLS para distribuição, garantindo compatibilidade nativa com dispositivos Apple, e DASH para outros dispositivos. A arquitetura é fortemente baseada em serviços gerenciados da AWS, incluindo AWS Elemental MediaConvert para transcodificação, MediaPackage para

- empacotamento just-in-time , e Lambda@Edge para execução de lógica customizada nos pontos de presença da CDN.
- YouTube: Operado pelo Google, utiliza a Google Global Cache, uma infraestrutura de CDN proprietária com presença em mais de 100 países, otimizada tanto para VoD quanto transmissões ao vivo em escala massiva. Pioneiro na adoção de codecs abertos, sendo o principal impulsionador do desenvolvimento do VP9 e, mais recentemente, do AV1. Utiliza DASH como protocolo primário de distribuição adaptativa, com fallback para progressive download em dispositivos legados. Implementa técnicas avançadas de pré-carregamento preditivo ( predictive prefetching ) baseadas em aprendizado de máquina para antecipar as próximas ações do usuário.

## 3.6.5 Tendências Arquiteturais Emergentes

As arquiteturas de streaming continuam evoluindo para atender a novos requisitos e aproveitar tecnologias emergentes:

- Multi-CDN e Content Steering : Utilização simultânea de múltiplas CDNs com alternância dinâmica baseada em desempenho e custo, conforme proposto por Rodrigues-Filho et al. (2024).
- Peer-to-Peer Assistido: Combinação de distribuição via CDN com compartilhamento peer-to-peer para reduzir custos de largura de banda, especialmente eficaz para eventos ao vivo de alta audiência.
- Streaming Descentralizado: Arquiteturas experimentais baseadas em redes blockchain para distribuição de conteúdo sem dependência de infraestrutura centralizada, embora ainda enfrentem desafios de latência e escalabilidade.

## 3.7 Análise das Fontes de Latência

A latência End-to-End (E2E) em um sistema de streaming não é gerada em um único ponto, mas é o somatório cumulativo dos atrasos introduzidos em cada etapa do complexo fluxo de trabalho de mídia. Bentaleb et al. (2025) propõem uma categorização detalhada dessas fontes em três grupos principais:

## 3.7.1 Latência de Preparação de Conteúdo

Esta categoria engloba todos os atrasos que ocorrem antes que o conteúdo deixe o servidor de origem:

- Captura e Processamento: Inclui os atrasos inerentes aos sensores das câmeras, conversão analógico-digital e processamento inicial de sinal.
- Codificação: O codificador necessita de um buffer de entrada para analisar a complexidade da cena e aplicar a compressão eficiente. O tamanho do Group of Pictures (GOP) é um fator crítico; GOPs menores reduzem a latência, mas podem comprometer a eficiência de compressão ao reduzir a proporção de quadros preditivos.
- Empacotamento: Refere-se ao tempo necessário para encapsular o fluxo de vídeo codificado em segmentos ou chunks compatíveis com os protocolos de distribuição.

## 3.7.2 Latência de Entrega de Conteúdo

Refere-se ao tempo de propagação do conteúdo através da infraestrutura de rede:

- Ingestão (First Mile): O tempo de transmissão do codificador até o servidor de origem ou ponto de entrada da CDN.
- Distribuição: O tempo de propagação do conteúdo através da hierarquia de caches da CDN até alcançar o servidor de borda ( Edge Server ) mais próximo do usuário.
- Última Milha (Last Mile): Atransmissão final da borda até o cliente. Fatores como Round-Trip Time (RTT), jitter, perda de pacotes e congestionamento impactam severamente esta etapa, especialmente em redes móveis e Wireless Fidelity (Wi-Fi). O fenômeno de Bufferbloat (excesso de buffer em roteadores intermediários) pode exacerbar significativamente a latência percebida.

## 3.7.3 Latência de Consumo de Conteúdo

Ocorre inteiramente no dispositivo do usuário final:

- Buffer do Player : Frequentemente o componente mais significativo da latência total. O player armazena intencionalmente uma quantidade de mídia para absorver variações na chegada dos pacotes ( jitter ) e prevenir interrupções na reprodução.
- Decodificação e Renderização: O tempo computacional necessário para decodificar o fluxo comprimido e renderizar os quadros na tela do dispositivo.

## 3.8 Protocolos de Streaming de Vídeo

Conforme detalhado na análise de Bentaleb et al. (2025), a arquitetura de streaming moderna é segmentada em três estágios funcionais, cada um empregando protocolos específicos otimizados para seus requisitos particulares: Contribuição, Ingestão e Distribuição.

## 3.8.1 Media Contribution (Contribuição de Mídia)

Aetapa de contribuição envolve o transporte do vídeo de alta fidelidade do local de captura para o centro de processamento (BENTALEB et al., 2025). Os protocolos aqui são tipicamente baseados em push e priorizam a confiabilidade e a baixa latência sobre redes não gerenciadas.

- RTMP: Um padrão legado baseado em TCP. Embora tenha sido descontinuado para entrega final (devido à falta de suporte em navegadores modernos), permanece amplamente utilizado para o envio de vídeo para plataformas como YouTube e Twitch devido à sua onipresença em software de transmissão.
- Secure Reliable Transport (SRT): Um protocolo de código aberto baseado em User Datagram Protocol (UDP) que emergiu como o sucessor moderno do RTMP. O SRT oferece baixa latência, criptografia robusta e mecanismos avançados de recuperação de perda de pacotes Automatic Repeat Request (ARQ), sendo ideal para contribuição via Internet pública imprevisível.
- Reliable Internet Stream Transport : Um padrão aberto focado na interoperabilidade entre diferentes fornecedores, projetado para garantir a transmissão confiável de vídeo com qualidade de broadcast sobre a Internet.

## 3.8.2 Media Ingest (Ingestão de Mídia)

A ingestão conecta a saída do processo de codificação à infraestrutura de distribuição (CDN) (BENTALEB et al., 2025).

- DASH Industry Forum (DASH-IF) Live Media Ingest : Uma especificação técnica que padroniza interfaces para a ingestão de arquivos CMAF utilizando verbos HTTP (POST ou PUT). Isso facilita a interoperabilidade entre codificadores de diferentes fabricantes e servidores de origem ou CDNs.
- WebRTC-HTTP Ingestion Protocol (WHIP): Um protocolo emergente que padroniza a ingestão de fluxos WebRTC via HTTP, simplificando drasticamente a arquitetura para aplicações de transmissão ao vivo de ultra-baixa latência a partir de navegadores web .

## 3.8.3 Media Distribution (Distribuição de Mídia)

A distribuição é a etapa final e mais desafiadora em termos de escala, responsável por entregar o conteúdo a milhões de espectadores simultâneos (BENTALEB et al., 2025).

- Moving Picture Experts Group -DASH (MPEG-DASH) e HLS: Protocolos baseados em HTTP ( pull-based ) que dominam o mercado atual. Neles, o vídeo é segmentado em pequenos arquivos que são baixados progressivamente pelo cliente. Essa abordagem facilita a passagem por firewalls e o uso de CDNs HTTP padrão para escalabilidade massiva.
- Low-Latency Extensions ( Low-Latency HLS e Low-Latency DASH): Extensões desenvolvidas para mitigar a latência inerente aos protocolos baseados em segmentos, visando a faixa de 2 a 5 segundos. Elas se apoiam em duas tecnologias habilitadoras fundamentais:
- Chunked Encoding/packaging O formato Chunked Encoding permite a subdivisão dos segmentos de vídeo em unidades menores chamadas chunks (fragmentos), que podem ser decodificados independentemente antes que o segmento completo seja recebido.
- Chunked Transfer Encoding (CTE): Um recurso do HTTP/1.1 que

permite ao servidor iniciar o envio da resposta HTTP antes que ela esteja completa. Combinado com o Chunked Encoding , permite que o player inicie o download e a decodificação do início de um segmento enquanto o codificador ainda está processando o final dele, reduzindo drasticamente a latência de empacotamento e transmissão.

- High Efficiency Streaming Protocol (HESP): Uma alternativa disruptiva que visa latência sub-segundo. O HESP utiliza uma abordagem baseada em frames de inicialização rápida para permitir a troca instantânea de canais e o uso de buffers extremamente reduzidos, desafiando o paradigma tradicional baseado em segmentos do DASH e HLS.

## 3.8.4 Suporte de Rede e MEPG - Server and Network-Assisted DASH (MPEG-SAND)

Para aprimorar a escalabilidade e a QoE, a arquitetura de distribuição evoluiu para incorporar inteligência na rede. O padrão MPEG-SAND define uma arquitetura de comunicação bidirecional entre clientes DASH e elementos de rede DASH Network Elements (DNE). Isso permite que CDNs e servidores de borda forneçam assistência à tomada de decisão do cliente, possibilitando otimizações como gerenciamento de tráfego coordenado, balanceamento de carga inteligente e prevenção de oscilações de qualidade em redes congestionadas (TIMMERER et al., 2025).

## 3.8.5 Edge Computing no Streaming

A computação de borda ( Edge Computing ) desempenha um papel vital na redução da latência e na melhoria da eficiência. Além do tradicional cache de conteúdo, os nós de borda modernos são capazes de realizar tarefas computacionalmente intensivas, como transcodificação just-in-time , empacotamento dinâmico e inserção de anúncios personalizada. Timmerer et al. (2025) enfatizam que o processamento na borda é indispensável para viabilizar aplicações de próxima geração, como vídeo volumétrico e imersivo, aproximando o processamento do usuário final e aliviando a carga no backbone da rede.

## 3.8.6 Protocolo HTTP e sua Evolução no Streaming

O Hypertext Transfer Protocol (HTTP) constitui a camada de aplicação fundamental sobre a qual operam os modernos sistemas de HTTP Adaptive Streaming (HAS). A evolução deste protocolo tem sido impulsionada pela necessidade de entregar conteúdo multimídia de forma eficiente e com latência reduzida.

- HTTP/1.1: Padronizado originalmente na RFC 2616 (FIELDING et al., 1999) e refinado em diversas atualizações subsequentes (FIELDING; RESCHKE, 2014c; FIELDING; RESCHKE, 2014d; FIELDING; RESCHKE, 2014b; FIELDING; LAFON; RESCHKE, 2014; FIELDING; NOTTINGHAM; RESCHKE, 2014; FIELDING; RESCHKE, 2014a), esta versão introduziu o conceito de conexões persistentes Keep-Alive . Embora tenha reduzido a sobrecarga do handshake TCP, o protocolo sofre com o bloqueio de cabeça de fila ( Head-of-Line Blocking ) no nível da aplicação. Nesse cenário, o atraso no processamento de uma requisição bloqueia as subsequentes na mesma conexão, o que pode ocasionar o esvaziamento do buffer do reprodutor ( player ).
- HTTP/2: Definido na RFC 7540 e atualizações (BELSHE; PEON; THOMSON, 2015; THOMSON; BENFIELD, 2022), representou uma mudança paradigmática ao introduzir a multiplexação binária de fluxos.
- Multiplexação: Permite que o cliente solicite áudio, vídeo e metadados simultaneamente na mesma conexão TCP, otimizando o uso da largura de banda.
- Server Push : Recurso para envio antecipado de segmentos. Contudo, sua implementação eficaz em streaming mostrou-se complexa devido à dificuldade em prever o estado do buffer e a adaptação de taxa de bits.

Apesar das inovações, por operar sobre o TCP, o HTTP/2 permanece suscetível ao bloqueio de cabeça de fila no nível de transporte em redes com perda de pacotes.

- HTTP/3: A iteração mais recente (RFC 9114 (BISHOP, 2022)) opera sobre o protocolo de transporte QUIC (IYENGAR; THOMSON, 2021), que utiliza UDPemsubstituição ao TCP. O HTTP/3 mitiga as limitações em redes móveis

## modernas através de:

- Eliminação de Bloqueio: Devido à independência dos fluxos, a perda de pacotes de um segmento de vídeo não impacta a entrega de segmentos paralelos.
- Handshake Otimizado: O QUIC integra a conexão e a criptografia TLS 1.3, reduzindo drasticamente o tempo de início ( startup time ).
- Migração de Conexão: O uso de Connection IDs assegura a continuidade do streaming durante a transição entre redes (ex.: Wi-Fi para 5G).

Segundo Bentaleb et al. (2025), o HTTP/3 é fundamental para viabilizar aplicações de streaming de ultra-baixa latência, oferecendo confiabilidade sem as penalidades de retransmissão típicas do TCP.

## 3.9 Players e Algoritmos de Adaptação

Nolado do cliente, a inteligência do sistema reside no player de vídeo. O dash.js destaca-se como a implementação de referência de código aberto para o padrão MPEG-DASH, sendo uma ferramenta crucial para a pesquisa e desenvolvimento de novos algoritmos de adaptação (ABR). Além dele, o ecossistema conta com opções robustas como o Shaka Player (focado em robustez e DRM), o hls.js (que viabiliza HLS em navegadores via MSE) e o ExoPlayer (padrão para o ecossistema Android) (BENTALEB et al., 2025).

O player é responsável por orquestrar toda a sessão de streaming : baixar e analisar o manifesto, estimar a largura de banda disponível e solicitar os segmentos de mídia apropriados. A eficácia desses algoritmos determina diretamente a QoE do usuário.

## 3.9.1 Algoritmos ABR

O coração de qualquer player HAS é o algoritmo ABR, que toma decisões dinâmicas sobre qual qualidade de vídeo solicitar a cada momento. Timmerer et al. (2025) classificam esses algoritmos em quatro categorias principais:

- Baseados em Vazão ( Throughput-based ): Utilizam médias harmônicas do

- histórico de downloads recentes para prever a largura de banda futura. São simples, mas podem ser instáveis em redes voláteis.
- Baseados em Buffer ( Buffer-based ): Tomam decisões baseadas principalmente no nível de ocupação do buffer de reprodução. Priorizam evitar interrupções ( stalling ), sendo mais robustos a variações bruscas de rede, mas podem demorar a convergir para a melhor qualidade visual.
- Híbridos: Combinam estimativas de vazão e o estado do buffer para obter o melhor dos dois mundos, equilibrando estabilidade e responsividade.
- Baseados em Aprendizado de Máquina (ML-based): Representam a fronteira da pesquisa, utilizando técnicas como Reinforcement Learning para aprender políticas de adaptação ótimas através da interação contínua com o ambiente de rede complexo.

## 3.9.2 Controle de Velocidade de Reprodução ( Playback Speed Control )

Emcenários de baixa latência, a ABR isolada é insuficiente. É necessário gerenciar ativamente a latência (o atraso em relação ao tempo real). Bentaleb et al. (2025) descrevem o mecanismo de controle de velocidade de reprodução como uma ferramenta essencial:

- Aceleração ( Catch-up ): Se o player acumular um atraso excessivo (por exemplo, após um evento de rebuffering ), ele pode aumentar imperceptivelmente a velocidade de reprodução (ex: para 1.1x). Isso permite consumir o buffer mais rapidamente e reduzir a latência gradualmente, sem a necessidade de cortes abruptos no áudio ou vídeo, utilizando algoritmos de time-stretching com correção de pitch .
- Desaceleração: Inversamente, se o buffer estiver perigosamente vazio devido à instabilidade da rede, o player pode reduzir levemente a velocidade (ex: para 0.95x) para acumular dados antes de ser forçado a parar a reprodução, trocando um aumento temporário na latência pela continuidade da exibição.

## 3.9.3 Considerações de Configuração

Independentemente da tecnologia escolhida, configurações críticas para servidores de streaming incluem:

- Cross-Origin Resource Sharing (CORS): Habilitação de cabeçalhos CORS para permitir que players web hospedados em domínios diferentes acessem os segmentos de vídeo.
- Compressão: Desabilitação de compressão gzip/brotli para arquivos de vídeo (que já estão comprimidos), mas habilitação para manifestos (MPD, M3U8) e metadados.
- Byte-Range Requests : Suporte a requisições HTTP de faixa de bytes ( Range header ) para permitir busca ( seeking ) eficiente no vídeo.
- Cache-Control Headers : Configuração adequada de cabeçalhos de cache para segmentos ( cache longo) e manifestos ( cache curto ou sem cache para conteúdo ao vivo).
- Connection Pooling : Reutilização de conexões TCP/TLS para reduzir overhead de handshake .

## 3.10 Trabalhos Correlatos

A área de streaming de vídeo tem sido objeto de intensa investigação científica, dada a sua predominância no tráfego da Internet global e a constante evolução das tecnologias subjacentes. A RSL conduzida neste trabalho permitiu identificar estudos relevantes que abordam diferentes facetas do problema, desde a análise de infraestruturas comerciais até propostas de arquiteturas futuras para redes 6G. Nesta seção, destacam-se três trabalhos que representam o estado da arte e que dialogam diretamente com os objetivos desta monografia.

Suman, Moon e Choi (2022) realizaram um estudo comparativo aprofundado das infraestruturas e estratégias de streaming das três maiores plataformas globais: Netflix, Amazon Prime Video e YouTube. Através de uma abordagem experimental baseada em engenharia reversa e análise de tráfego criptografado, os autores deduziram modelos de QoS e caracterizaram o comportamento dos algoritmos ABR em cenários reais. O estudo concluiu que, embora todas as plataformas utilizem o

padrão DASH sobre TCP (com exceção do YouTube que já experimentava QUIC), existem diferenças significativas nas estratégias de buffering e na agressividade dos algoritmos de adaptação, impactando diretamente a experiência do usuário em redes instáveis.

Em uma perspectiva mais abrangente, Timmerer et al. (2025) apresentam uma revisão holística dos avanços recentes em HAS. O trabalho cobre toda a cadeia de entrega de vídeo, desde as novas tecnologias de codificação (como VVC e LCEVC)eempacotamento (CMAF), até os protocolos de transporte e algoritmos de reprodução. Os autores analisam o trade-off entre a complexidade computacional dos novos codecs e a economia de largura de banda, além de explorarem o papel da inteligência artificial na otimização de todo o fluxo de mídia.

A Tabela 4 apresenta uma síntese comparativa entre os trabalhos relacionados selecionados e a proposta desta pesquisa, destacando as principais características e o foco de cada abordagem.

Tabela 4 - Comparativo entre Trabalhos Correlatos e a Proposta Atual

| Características / Trabalhos               | Suman, Moon e Choi (2022) | Timmerer et al. (2025) | Alsader, Barakabitze e Mkwawa (2025) | Este Trabalho |
| ----------------------------------------- | ------------------------- | ---------------------- | ------------------------------------ | ------------- |
| Análise Experimental de Plataformas Reais | Sim                       | Não                    | Não                                  | Sim           |
| Revisão de Algoritmos ABR e Codecs        | Não                       | Sim                    | Sim                                  | Sim           |
| Foco em Edge Computing e HTTP/3           | Sim                       | Sim                    | Sim                                  | Sim           |
| Proposta de Otimização de Parâmetros QoE  | Não                       | Sim                    | Sim                                  | Sim           |

Fonte: Elaborado pelo autor.

Diferentemente de Suman, Moon e Choi (2022), que foca na análise de plataformas fechadas, e de Timmerer et al. (2025) e Alsader, Barakabitze e Mkwawa (2025), que oferecem visões panorâmicas e teóricas, este trabalho propõe uma abordagem prática e experimental. O objetivo é implementar e avaliar um protótipo arquitetural que combine as tecnologias de ponta identificadas (Edge Computing, HTTP/3 e ABR otimizado) para quantificar seus benefícios em cenários controlados, preenchendo a lacuna entre a teoria e a implementação prática em ambientes de código aberto.