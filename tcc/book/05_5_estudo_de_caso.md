## CHAPTER 5: 5 ESTUDO DE CASO

Este capítulo apresenta a fase a ser desenvolvida na continuidade do trabalho (TCC-II), a qual terá como propósito implementar o protótipo concebido na Fase 1, medir seu comportamento sob condições controladas e explicar as relações observadas por meio de um estudo de caso instrumental. A transição da abordagem exploratória para a descritiva-explicativa permitirá a validação empírica da arquitetura proposta e a investigação experimental dos trade-offs identificados no referencial teórico.


# Adicionar aqui as principais caracteristicas do problema explorado:
-- Videos de 100mb
-- Videos Curtos
-- 100 mil usuários ativos
-- ??
-- ??

As etapas planejadas para execução futura são:

- Desenvolvimento do Protótipo Integral: Será realizada a implementação completa e integrada dos cinco módulos arquiteturais especificados no Capítulo 4: ingestão, transcodificação, empacotamento, distribuição e reprodução. A implementação seguirá as especificações técnicas e a stack tecnológica definidas na fase de concepção, utilizando Docker para containerização e garantindo a reprodutibilidade dos experimentos.
- Desenho Experimental (Estudo de Caso): Será elaborado um plano de experimentos rigoroso, estabelecendo as variáveis independentes (parâmetros a serem manipulados, tais como codec - H.264, HEVC, AV1 -, bitrate , número de representações na bitrate ladder e duração dos segmentos) e as variáveis dependentes (métricas a serem medidas, incluindo utilização de CPU/memória, latência de rede, tempo de início da reprodução, taxa de rebuffering e oscilações de qualidade). Serão definidos cenários de teste que simulem condições realistas de uso, variando sistematicamente os parâmetros para permitir a análise comparativa.
- Coleta de Dados e Instrumentação: Acoleta de dados será realizada através da execução automatizada dos cenários de teste em um ambiente controlado. Serão empregados os seguintes instrumentos de coleta :
- Monitoramento de Servidor: Ferramentas de observabilidade (Prometheus e Grafana) serão configuradas para registrar, em tempo real, o consumo de recursos computacionais (CPU, memória RAM, I/O de disco) e métricas de rede (vazão, latência, perda de pacotes).
- Telemetria do Cliente: O player de vídeo (dash.js) será instrumentado

- para capturar e transmitir métricas de QoE e QoS para um servidor de logs centralizado (InfluxDB). As métricas incluirão startup time , eventos de rebuffering , bitrate médio, oscilações de qualidade e nível do buffer ao longo do tempo.
- Análise de Dados: A análise dos dados coletados seguirá uma abordagem quantitativa e comparativa, estruturada em três dimensões complementares:
- Análise Estatística Descritiva: Serão aplicadas técnicas estatísticas descritivas (médias, medianas, desvios padrão, percentis) para caracterizar o comportamento do sistema em cada cenário experimental, identificando tendências centrais e variabilidade.
- Triangulação de Dados: Será realizado o confronto sistemático entre as métricas de desempenho do servidor (lado da oferta) e as métricas de QoE do cliente (lado da demanda) para validar as relações de causa e efeito entre configurações arquiteturais e experiência percebida pelo usuário.
- Comparação com a Literatura: Os resultados obtidos serão contrastados com os trabalhos relacionados identificados na RSL e com os referenciais teóricos estabelecidos, permitindo confirmar ou refutar as hipóteses iniciais e situar as contribuições do trabalho no contexto do estado da arte em arquiteturas de streaming .