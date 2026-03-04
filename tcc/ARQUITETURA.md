Caracteristicas da arquitetura ( um outro termo para requisitos não funcionais )
- Especifica uma consideração de fora do dominio ( explicita ) 
- Influencia algum aspecto estrutural de design ( implicita )
- É essencial ou importante para o sucesso da aplicação ( Caracteristica da aruiqtetura ) 


Subdividimos as caracteristicas da arquitetura em implicita versus explicita. 
 1. Implicitas raramente aparece nos requisitos, embora seja necessário para o sucesso. Por exemplo: Disponibilidade, confiabilidade e segurança embasam todas as arquiteturas mas raramente são especificadas nos documentos de design. Os arquitetos devem utilizar seu conhecimento do dominio do problema para revelar essas caracteristicas da arquietura durante a fase de análise. Por exemplo, um trading pode não precisar especificar uma baixa latencia em todo sistema, embora os arquitetos nesse dominio do problema saibam como isso é essencial
 2. Explicitas na arquitetura aparecem nos documentos de requisitos ou em outras instruções especificas.


Caracteristicas operacionais da arquitetura
- Disponibilidade: Por quanto tempo o sistema precisa ficar disponível (se for 24/7, é preciso ter etapas para permitir que o sistema fique ativo rápido no caso de qualquer falha).
- Continuidade: Capacidade de recuperação de desastres.

- Recuperabilidade: Requisitos de continuidade do negócio (por exemplo, no caso de desastres, com que rapidezo sistema precisa ficar online de novo?). Isso afetará a estratégia de backup e os requisitos parao hardware duplicado.
- Confiabilidade/segurança: Avalia se o sistema precisa ser à prova de falhas ou se tem uma missão crítica no modo como afeta a vida das pessoas. Se ele falha, custará muito dinheiro para a empresa?
- Robustez: A capacidade de lidar com condições de erro e limites durante a execução, caso a conexão de internet caia ou se há falta de energia ou falha no hardware.
- Desempenho: Inclui teste de estresse, análise de pico, análise da frequência das funções usadas, capacidade requerida e tempos de resposta. Por vezes, a aceitação do desempenho requer um exercício próprio, levando meses para concluir. 
1.  Escalabilidade: A capacidade de o sistema rodar e operar quando o número de usuários ou requisições aumenta.
2. Elasticidade: A escalabilidade mede o desempenho dos usuários simultâneos. A elasticidade mede a capacidade de o sistema lidar com picos de requisições.

Caracteristicas estruturais da arquitetura
- Configuração: A capacidade dos usuários finais de mudar com facilidade os aspectos de configuração do software (com interfaces úteis).
- Extensão: Como é importante ligar as novas partes da funcionalidade.
- Instabilidade: Facilidade de instalação do sistema em todas as plataformas necessárias.
- Aproveitamento/ reutilização: Capacidade de aproveitar os componentes comuns em vários produtos.
- Localização: Suporte para vários idiomas nas telas de entrada/consulta nos campos de dados; nos relatórios, requisitos de caracteres multibytes e unidades de medidas ou moedas.
- Manutenção: Quão facilmente aplica as alterações e melhora o sistema?
- Portabilidade: O sistema precisa rodar em mais de uma plataforma? (Por exemplo, o front-end precisa rodar no Oracle e no banco de dados SAP?)
- Suporte: De qual nível de suporte técnico a aplicação precisa? Qual nível de registro e outras facilidades são requeridos para depurar os erros no sistema?
- Atualização: A capacidade de atualizar com facilidade/rapidez uma versão prévia dessa aplicação/solução para uma versão mais nova nos servidores e nos clientes.


Caracteristicas Transversais da Arquitetura
- Acessibilidade: Acesso a todos os usuários, imclusive com deficiencias, como daltonismo e perda auditiva.
- Armazenamento: Os dados precisarão ser armazenados ou excluídos após um periodo de tempo? (Por exem contas do cliente serão excludas apos tres meses ou marcadas como obsoletas e armazen
em um banco de dados secundário para futuro acesso.)
- Autenticação: Requisitos de segurança para assegurar que os usuários são quem dizem ser.
- Autorização: Requisitos de segurança para assegurar que os usuários possam acessar apenas era tope na aplicação (por caso de uso, subsistema, página web, regra comercial, nível do campet
- Legalidade: Com quais restrições legais o sistema opera (proteção de dados, Sarbanes Oxley, GDRei)
- Quais direitos de reserva a empresa requer? Alguma regulação no modo como a aplicaça e.
criada ou implantada?
- Privacidade: A capacidade de ocultar as transações dos funcionários internos da empresa (transações criptografadas para que até os DAs e os arquitetos de rede não possam vê-las).
- Segurança: Os dados precisam ser criptografados no banco de dados? Criptografados para a comunici rede entre os sistemas internos? Qual tipo de autenticação precisa existir para o acesso remo.
do usuário?
- Suporte: De qual nível de suporte técnico a aplicação precisa? Qual nível de registro e outras facilidas. são necessários para depurar os erros no sistema?
- Usabilidade/ viabilidade: O nível de treinamento requerido para os usuários atingirem seus objetivos com a aplicaço solução. Os requisitos de utilização precisam ser tratados com a mesma seriedade de quara outra questão arquitetural.



Tradução das preocupações de domínio nas caracteristicas da arquitetura
- Fusões e aquisições: Interoperabilidade, escalabilidade, adaptabilidade e extensibilidade.
- Lançamento no mercado: Agilidade, testabilidade e implementabilidade.
- Satisfação do usuário: Desempenho, disponibilidade, tolerância a falhas, testabilidade, implementabilidade, agilidade e segurança.
- Vantagem competitiva: Agilidade, testabilidade, implementabilidade, escalabilidade, disponibilidade e tolerância a falhas.
- Tempo e orçamento: Simplicidade e viabilidade.

Extraindo Características da Arquitetura dos Requisitos. 


Katas de Arquitetura: 


1.1 Exemplo: 

Estudo de caso - Silicon Sandwiches. 
Descrição: 
- Uma loja de sanduiches nacional permite o pedido online ( além do serviço por telefone atual)

Usuários: 
- Milhares, talvez um dia, milhões. 

Requisitos: 
- Os usuários farão os pedidos, então terão um tempo para escolher seu sanduiche e orientações até a loja ( que deve integrar vários serviços de mapas externos que incluem informações do trânsito).
- Se a loja oferece um serviço de delivery, envia o entregador com o sanduiche para o usuário.
- Acessibilidade do dispositivo móvel
- Oferece promoções/ofertas diariamente em todo o pais.
- Oferece promoções/ofertas diariamente no local.
- Aceita pagamento online, pessoalmente ou na entrega.
  
Contexto Adicional 
- As lojas de sanduíche são franquias, cada uma com um proprietário diferente. 
- A matriz tem planos para, em brevem expandir para o exterior. 
- A meta da empresa é contratar mão de obra barata para a maximizar o lucro.




Estudos de caso - Streaming de vídeos sob-demanda. 


1.2 Streaming de vídeo:

Estudo de Caso - Streaming de video sob demanda 
- Descrição: 
Um serviço de streaming de vídeo sob demanda, permite o cadastro de vídeos e disponibiliza via web para os usuários assistirem de forma online. O serviço é acessado por dispositivos web e mobile. 

Requisitos: 
 - Upload - Os usuários administradores da plataforma devem ser capazes de fazer upload de vídeos .
 - Streaming - Os usuários devem ser capazes de assistir os videos da plataforma exclusivamente de forma online.


Caracteristicas do sistema: 
- O sistema deve ter baixa latencia de streaming, mesmo em situações de largura de banda baixa (< 400ms).
- O sistema deve operar em modo de alta disponibilidade 24/7
- O usuário deve conseguir assistir em diferentes dispositivos.
- O usuário assiste em média 3 videos por dia.
- Cada upload de video tem em média 300mb
- Em horário de pico e em campanhas, o acesso pode chegar a 500 mil usuários simultâneos.
- Em média, os sistema possuí cerca de 100 mil usuários simultâneos.
- Os usuários administradores realizam cerca de 30 uploads de vídeos por dia. 

Estimativas do sistema:
- Operações de Streaming: 100mil views * 3 videos = 300mil viewers por dia
- Capacidade de armazenamento: 300mb por vídeo * 30 uploads = 9.000mb = 9gb/dia. 
- Latencia de streaming: 400ms


Descobrindo os componentes: 

1. Usuários -> 
2. Vídeos -> 
3. Metadados dos vídeos -> 
4. Armazenamento: Banco de dados - Sharding  ( Cassandra )
5. Streaming: SRS ou NGINX -> 
6. Telemetria: Módulo 



Definição dos serviços/endpoints: 
1. Upload-Video
2. ...
3. ..


Definição em diagramas 
- [Veja as definições dos diagramas aqui](DIAGRAMAS.md)


