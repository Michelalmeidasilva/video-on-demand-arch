

Próximos passos:

1. Como testar esse sistema?

2. Como metrificar esse sistema?

3. Como escalar esse sistema? 

4. Texto: Propõe-se, portanto, o desenvolvimento de uma arquitetura
de referência aberta que permita a análise técnica dos custos computacionais e de
infraestrutura necessários para atingir níveis de serviço comparáveis aos grandes players
do mercado - 
Pergunta 1: Por que você precisa implementar para estimar estes custos? Acredito que
 a literatura existente já possa dar bons indícios para embasar uma estimativa 
como esta, de modo que o trabalho poderia ser apenas descritivo dados os seus objetivos.

Pergunta 2: É possível fazer uma implementação em escala reduzida que
 permita projetar custos em larga escala? Isto precisa ser discutido e demonstrado.

6. Texto: Especificamente, questiona-se: como diferentes combinações de codecs, protocolos e estratégias de
empacotamento impactam o desempenho e a eficiência de uma arquitetura de streaming - 
Pergunta: Como pretendes avaliar isso?

7. Texto:  O objetivo geral do trabalho é conceber, fundamentar e propor uma arquitetura de
streaming de vídeo, utilizando tecnologias de código aberto, para servir como plataforma
de pesquisa na investigação experimental dos trade-offs entre desempenho, consumo de
recursos computacionais e QoE do usuário final. A partir deste, destacam-se os objetivos
específicos da fase 1 e fase 2.

Pergunta 1: Apontar como seria uma arquitetura utilizando recursos de código aberto, entendo que seria ok. Desenvolver e testar efetivamente uma, considerando partir da definição de requisitos, me parece algo amplo demais para o tempo que tens no TCC.

Estes pontos foram discutidos no tempo da apresentação e serão todos abordados no TCC-2.

8. Texto: Em referencial teórico, é apresentada a parte relacionada a "Servidores", esta parte foi foi removida, porém no TCC-2 será abordado propriamente. 

9. Foi Definido uma nova seção para explicar métricas de QOE e QOS, porém no TCC-2  serão definidas de uma forma mais objetiva as métricas

10. Comparativos entre trabalhos correlatos e a proposta atual não ficou claro. Estes pontos serão considerados e reajustados.

11. Texto:  Início do referencial teorico  página 51. -
Questionamento:  Um capítulo de fundamentação Poderia ter um organograma logo no início que mostrasse hierarquicamente, como cada tópico se insere dentro do macro assunto da distribuição de vídeo, de modo que este organograma pudesse servir para organizar o texto que vem a seguir, aproximando tópicos que são dentro do mesmo escopo.

12. Considerar uma explicação sobre os requisitos funcionais e não funcionais baseado em literatura, 
- Pergunta: Por exemplo, quem os definiu e por que?

13. Considerar servidor especializado em streaming como o SSR
14. Como testar essa arquitetura? ( pensar em cada 1 das etapas e como distribuir e simular latencias, e etc??? e qual dessas partes podem ser abstraidas e manter a ideia do projeto ainda? )
15. Estudar sobre grandes arquiteturas de streaming como  Netflix, Disney e etc... para entender como elas operam
16. Custos de infra, como calcular? 
17. Como simular essa arquitetura?
18. Discussão sobre o estudo de caso se não deveria se encaixar em algum outro formato. ()  