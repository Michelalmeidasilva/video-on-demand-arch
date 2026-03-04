## CHAPTER 1: 1 INTRODUÇÃO

O consumo de vídeo constitui, atualmente, a parcela majoritária do tráfego global de Internet, com projeções que indicam um crescimento contínuo e acentuado para os próximos anos (ERICSSON, 2024). Este cenário impõe desafios técnicos significativos à eficiência das arquiteturas de streaming , particularmente no que concerne aos trade-offs entre qualidade de transmissão, consumo de recursos computacionais e latência.

Conforme destacado por Laghari et al. (2023) em revisão sistemática sobre o estado da arte em streaming de vídeo, a área enfrenta obstáculos complexos relacionados à largura de banda, custos de infraestrutura e heterogeneidade de dispositivos, especialmente na reprodução de conteúdos de alta resolução. Embora se observem avanços notáveis em codecs e protocolos, persiste uma lacuna técnica na integração desses componentes. Nota-se a ausência de uma arquitetura aberta que cubra todo o pipeline de vídeo e que seja, simultaneamente, economicamente viável e capaz de suportar cargas massivas de tráfego (alta escala), sem a dependência exclusiva de soluções proprietárias do tipo 'caixa-preta'.

Nesse contexto, o presente trabalho, caracterizado como uma pesquisa aplicada experimental, insere-se precisamente nessa lacuna. A justificativa para esta pesquisa fundamenta-se na necessidade de superar a barreira de implementação prática das arquiteturas de alta escala. Propõe-se, portanto, o desenvolvimento de uma arquitetura que sistematize esses conceitos teóricos em uma implementação funcional.

O trabalho busca não apenas conceber tal plataforma, mas utilizá-la como instrumento para estudos futuros em otimização de QoE. A principal contribuição pretendida é dupla: a proposta de uma metodologia de desenvolvimento e avaliação, e a geração de conhecimento explicativo sobre o comportamento do pipeline de streaming sob condições controladas.

Para atingir os objetivos propostos, adotou-se uma abordagem metodológica mista, organizada em duas fases complementares:

- Na fase inicial (TCC-I), a natureza da pesquisa foi predominantemente exploratória. O foco recaiu sobre a investigação e o entendimento do domínio do problema, a seleção das tecnologias open-source mais adequadas e a proposição de um modelo arquitetural viável. Esta etapa é fundamental para o mapeamento de soluções e a definição dos parâmetros para a investigação posterior.
- Na fase subsequente (TCC-II), a pesquisa evoluirá para um caráter descritivo e

explicativo, materializada por um estudo de caso instrumental. O protótipo definido na primeira fase será implementado, e seu comportamento será observado, medido e descrito sob diferentes condições operacionais. Buscar-se-á não apenas relatar os resultados (descrição), mas explicar as relações de causa e efeito entre as configurações do sistema e as métricas de desempenho obtidas (explicação).

## 1.1 Problema de pesquisa

O problema central desta investigação reside na complexidade de orquestração de uma arquitetura de streaming de Vídeo sob Demanda (VoD) que atenda a requisitos de disponibilidade e escalabilidade, mas em um ambiente controlado. Especificamente, questiona-se: como diferentes combinações de codecs , protocolos e estratégias de empacotamento impactam o desempenho e a eficiência de uma arquitetura de streaming , quando submetida a condições de carga similares às de grandes distribuidores de conteúdo?

## 1.2 Objetivos

O objetivo geral do trabalho é conceber, fundamentar e propor uma arquitetura de streaming de vídeo, utilizando tecnologias de código aberto, para servir como plataforma de pesquisa na investigação experimental dos trade-offs entre desempenho, consumo de recursos computacionais e QoE do usuário final. A partir deste, destacam-se os objetivos específicos da fase 1 e fase 2.

## 1.2.1 Fase 1 - TCC-I (Abordagem Exploratória):

- Realizar RSL sobre os fundamentos de arquiteturas de streaming , abrangendo o estado da arte em protocolos de transporte adaptativo, codecs de vídeo modernos e infraestruturas de Content Delivery Network (CDN).
- Analisar comparativamente as tecnologias e ferramentas open-source disponíveis para cada etapa do pipeline de vídeo (ingestão, transcodificação, empacotamento e reprodução), selecionando a stack tecnológica mais adequada à solução proposta;

- Definir os requisitos funcionais e não funcionais da arquitetura, estabelecendo métricas-alvo para suportar escalabilidade e disponibilidade;
- Projetar o modelo arquitetural da solução de streaming VOD, detalhando o fluxo de dados desde a origem ( storage/origin server ) até a borda ( edge /CDN), incluindo estratégias de cache e balanceamento de carga.

## 1.2.2 Fase 2 - TCC-II (Abordagem Descritiva e Explicativa - Estudo de Caso):

- Desenvolver e integrar os módulos de ingestão, transcodificação, empacotamento, distribuição, monitoramento, reprodução e containerização/orquestração;
- Elaborar a modelagem de custos e capacidade, estimando os recursos computacionais (CPU, memória e largura de banda) necessários para processar vídeos de características definidas sob a carga estipulada;
- Conceber os cenários de teste e o plano de validação experimental, definindo as variáveis independentes ( codecs , bitrates , latência de rede) e as métricas de QoE a serem coletadas;
- Instrumentar um cliente de reprodução web para a coleta e reporte de métricas de QoE, tais como tempo para início da reprodução ( start-up time ), taxa de buffering e oscilações na qualidade do vídeo;
- Executar o estudo de caso submetendo o protótipo a diferentes condições operacionais, variando parâmetros como: codec , bitrate , protocolo de streaming , plataforma de distribuição e resolução de vídeo;
- Coletar e tabular as métricas de desempenho do sistema (servidor) e de QoE (cliente) para cada configuração testada;
- Analisar os resultados para descrever o comportamento do protótipo e explicar as relações de causa e efeito entre os parâmetros configurados e as métricas observadas, identificando os trade-offs mais relevantes para a engenharia da solução.

## 1.3 Metodologia

Baseando-se nos fundamentos metodológicos propostos por Prodanov e Freitas (2013), este capítulo delineia o percurso adotado para o desenvolvimento da pesquisa. A estrutura metodológica foi concebida para garantir o rigor científico, fundamentando a classificação do estudo e detalhando as etapas procedimentais que conduzem à consecução dos objetivos estabelecidos.

Quanto à sua natureza, a pesquisa classifica-se como aplicada. Conforme Prodanov e Freitas (2013), este tipo de pesquisa objetiva gerar conhecimentos para aplicação prática, dirigidos à solução de problemas específicos. O estudo foca na investigação experimental de trade-offs em arquiteturas de streaming de vídeo, visando preencher a lacuna de ferramentas abertas para análise de desempenho e QoE.

Em relação aos objetivos, o trabalho adota uma abordagem mista, combinando características exploratórias, explicativas e descritivas (PRODANOV; FREITAS, 2013). Apesquisa inicia-se como exploratória na primeira fase (TCC-I), com foco em estabelecer as bases teóricas e arquiteturais, além de proporcionar maior familiaridade com o problema, aprimorar ideias e estabelecer as bases para as ações subsequentes. Esta etapa é fundamental para a delimitação precisa do escopo e para a fundamentação das decisões arquiteturais do projeto. Posteriormente, evolui para uma abordagem descritiva e explicativa na segunda fase (TCC-II), na qual os fenômenos serão medidos e suas relações de causa e efeito, analisadas.

Quanto aos procedimentos técnicos, a estratégia de pesquisa selecionada é o estudo de caso (PRODANOV; FREITAS, 2013). Nessa abordagem, o protótipo de arquitetura a ser desenvolvido funciona como o 'caso' ou instrumento por meio do qual o fenômeno - o comportamento e os trade-offs do pipeline de streaming - será investigado em profundidade.

## 1.4 Organização

Orestante do trabalho está organizado conforme segue: no capítulo 2 é detalhada a aplicação do protocolo de RSL para compreensão do estado da arte, resultando na seleção dos trabalhos contendo informações relevante mais relacionadas aos objetivos; no capítulo 3 são apresentados conhecimentos fundamentais, oriundos da literatura selecionada, aplicados no escopo do trabalho; no capítulo 4 é proposta a arquitetura de solução a

ser avaliada no estudo de caso; no capítulo 5 é detalhado o planejamento do estudo de caso, amparado pela metodologia descritiva-explicativa; no capítulo 6 são destacadas as conclusões preliminares, bem como é apresentado o cronograma com as ações já realizadas e as futuras.