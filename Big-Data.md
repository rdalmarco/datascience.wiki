## Computação em nuvem
* A arquitetura da computação em nuvem é uma combinação da arquitetura de virtualização e a arquitetura de serviços web. Nesse modelo, os data centers desempenham um papel central, sendo responsáveis pelo processamento e armazenamento de dados. 

## Modelos
* Infraestrutura como Serviço (IaaS): É um modelo de computação em nuvem que oferece, por meio de um provedor de serviço, recursos de computação virtualizados. Esses recursos são servidores, armazenamento, rede e outros componentes de infraestrutura. É o modelo mais flexível de computação em nuvem, já que permite aos usuários o controle total sobre os seus recursos para configurar e personalizar a infraestrutura conforme às necessidades. 

* Plataforma como Serviço (PaaS): É um modelo de computação em nuvem que oferece uma plataforma para que os desenvolvedores criem, implementem e gerenciem aplicativos utilizando uma variedade de ferramentas e serviços. Nesse modelo os desenvolvedores trabalham nos seus projetos sem a necessidade de gerenciar a infraestrutura subjacente. 

* Software como Serviço (SaaS): É um modelo de computação em nuvem que oferece um software, por meio de um provedor de serviço. Esse provedor é encarregado por gerenciar a infraestrutura, atualizar o software, manter o funcionamento e segurança. O modelo SaaS difere do modelo tradicional de licença de software, em que o usuário compra uma cópia do software e instala nos seus dispositivos. O modelo SaaS é utilizado para uma variedade de aplicativos, como gerenciamento de relacionamento com os clientes (CRM), gerenciamento de recursos humanos (HRM), software de produtividade e compartilhamento de arquivos, como o Office 365 e o G-Suite Google Workspace. 

## Ferramentas
* Amazon Web Services (AWS): Plataforma líder de computação em nuvem que oferece serviços como o Amazon S3 para armazenamento e recuperação de dados escaláveis e seguros, Amazon Redshit para análise de grandes volumes de dados, Amazon Elastic Map Reduce para processamento de dados em larga escala, Amazon Athena para consultas interativas e Amazon QuickSight para visualização de dados. 

* Google Cloud Platform (GCP): Plataforma de computação em nuvem que inclui serviços como Google Cloud Storage para armazenamento de objetos escaláveis e seguros, BigQuery para análise de dados em larga escala, Dataflow para processamento de dados em tempo real e Dataproc para processamento de dados em lote, permitindo executar clusters do Hadoop e do Spark na nuvem. 

* Microsoft Azure: Plataforma de computação em nuvem da Microsoft, com serviços como Azure Storage para armazenamento e acesso fácil a grandes volumes de dados; Azure HDInsight para execução de clusters do Hadoop; Azure Stream Analytics para análise de dados em tempo real; e Power BI para visualização de dados com criação de relatórios e painéis interativos. 

## Metadados
* O que são: informações adicionais que descrevem os dados, permitindo que eles sejam localizados, compartilhados e usados de maneira precisa e eficiente.

* Metadados descritivos: apresentam informações sobre o conteúdo, contexto e estrutura dos dados, como título, autor, data, assunto, formato, linguagem, palavras-chave e afins.

* Metadados estruturais: apresentam a organização dos dados em um conjunto ou coleção, como campos, tabelas, arquivos, relacionamentos, hierarquias e afins. 

* Metadados administrativos: registram as informações sobre a origem, propriedade, licença, direito autoral, segurança, privacidade, acesso, entre outros aspectos impactam a gestão e a governança de dados.

* Metadados técnicos: apresentam as características técnicas dos dados, como resolução, qualidade, precisão, escala, referência espacial, tempo e afins.

## Repositórios centralizados de dados
* Data Lakes: São repositórios centralizados de dados que armazenam grandes volumes de dados brutos, estruturados, semiestruturados e não estruturados. Eles permitem a integração de dados de diversas fontes sem a necessidade de transformação prévia. 

* Data Warehouse: Repositório central que armazena grandes quantidades de dados históricos e atualizados de diferentes fontes dentro de uma organização. É usado para análises e tomada de decisões estratégicas, seguindo uma arquitetura dimensional com dados organizados em fatos e dimensões.

* Enquanto o Data Lake oferece mais flexibilidade de armazenamento, o Data Warehouse é mais focado em análises e tem uma estrutura mais organizada.

![image](https://github.com/rdalmarco/datascience/assets/111667173/9cf6be8f-8ad1-4d29-a579-6936a480abb9)
![image](https://github.com/rdalmarco/datascience/assets/111667173/6b741abb-32e4-4359-963e-d50050d5bb6a)

## Tipos de Agrupamentos de Dados em Big Data

* Modelos de conectividade: É uma técnica que busca identificar grupos ou clusters de dados com base nas relações e proximidade entre eles. Esses modelos são estruturados levando em consideração a proximidade dos dados no espaço em que estão inseridos. Dessa forma, os dados que estão mais próximos no espaço apresentam maior similaridade entre si, em contraste com aqueles que estão distantes. Os modelos de conectividade podem ser baseados em grafos ou vizinhanças.

* Modelos de Centróide: Os modelos de centróide são um tipo de algoritmo de clustering em que a similaridade entre os pontos de dados é definida pela proximidade desses pontos aos centróides (centro geométricos) dos clusters. Esses modelos visam identificar centróides que sejam representativos dos clusters e buscam encontrar o número ideal de clusters para o conjunto de dados. 

* Modelos de Distribuição: Os modelos de distribuição são utilizados para calcular a probabilidade de um elemento pertencer a um grupo ou não. Eles formam agrupamentos com base na probabilidade de que todos os pontos em um cluster tenham sido gerados por uma determinada distribuição de probabilidade.  

* Modelos de Densidade: Os modelos de densidade são ferramentas utilizadas para analisar e entender a distribuição de probabilidade de uma variável aleatória. Esses modelos são úteis em várias áreas, tais como estatística, física, engenharia, economia, entre outras. 

## Processo de Extração e Transformação de Dados
* Conjunto de tarefas realizadas nos dados brutos obtidos de diferentes fontes, visando a limpeza, normalização, integração e enriquecimento dos dados

* ETL: Em português, Extrair, Transformar e Carregar, é uma metodologia que automatiza as tarefas relacionadas com a transformação de dados para um formato adequado para análise e, na sequência, possibilita carregá-los em um sistema de armazenamento de dados (tais como Data Lake, Data Warehouse ou banco de dados NoSQL). No contexto do ETL, insere-se o processo de curadoria de dados de várias fontes, a fim de consolidar os dados formatados em um banco de dados unificado e, com isso, conduzir o carregamento dos dados transformados em um novo ambient. A transformação digital é fator chave na integração de dados de múltiplas fontes, tornando as técnicas de limpeza de dados e correção de erros questões essenciais para assegurar a qualidade dos dados.

* ETL x ELT: O ETL é o processo tradicional de transformação de dados, na ordem nas seguintes etapas: extração, transformação e carregamento dos dados.  Esse está mais alinhado para as organizações que necessitam integrar dados estruturados de fontes diferentes em um Data Warehouse para análise de negócios. O ETL tem mais efetividade quando os dados precisam ser limpos, organizados e transformados antes de serem armazenados em um Data Warehouse.
Já o ELT é mais adequado para organizações que precisam lidar com grandes volumes de dados estruturados e não estruturados em ambientes de Big Data. O ELT possibilita a captura de dados brutos em seu formato original, sem a necessidade de transformação imediata. Com isso, permite que as organizações explorem os dados não estruturados em seus formatos originais, como textos, imagens e vídeos. Possibilita que os usuários manipulem dados em tempo real, sem a necessidade de esperar por longos períodos de processamento e transformação.

![image](https://github.com/rdalmarco/datascience/assets/111667173/8d5222e4-af1b-41b6-b6f4-1f93019cdcbb)

## Modelos de Programação

* Map Reduce: Modelo de programação distribuída que permite processar grandes volumes de dados de forma eficiente e escalável. Ele foi desenvolvido pela Google para processar grandes conjuntos de dados em clusters de computadores, dividindo-os em tarefas menores e paralelizando o processamento em vários nós do cluster.O Map Reduce possui duas etapas:
1. A primeira etapa é a função Map, responsável por realizar o processamento paralelo dos dados. Ela recebe uma lista de pares (chave, valor) e aplica uma função a cada elemento da lista, gerando uma nova lista de pares (chave, valor). Cada elemento da nova lista é mapeado para uma chave específica e enviado para um dos nós do cluster para processamento posterior. Etapa que divide os dados em pequenos subconjuntos e os distribui para os nós do cluster. 

2. A segunda etapa é a função Reduce, responsável por agregar os resultados parciais gerados pela função Map. Ela recebe uma lista de pares (chave, lista de valores) e aplica uma função a cada elemento da lista, gerando um resultado final. Essa função é aplicada a cada chave em paralelo, permitindo que o processamento seja realizado de forma escalável e eficiente. Etapa que agrega os resultados parciais obtidos no mapeamento.

Esse modelo é amplamente utilizado em aplicações de Big Data, como análise de dados, mineração de dados e processamento de logs. Ele é especialmente útil para processar grandes quantidades de dados não estruturados, como textos, imagens e vídeos. Exemplo de uso: As organizações que possuem sensores em seus equipamentos, como medidores de energia, podem usar o MapReduce para analisar grandes volumes de dados de sensores, identificando padrões e insights valiosos para otimizar a eficiência operacional e economizar custos. 

* ElasticSearch: É um mecanismo de busca e análise de dados distribuído, utilizando o conceito de índices para organizar os dados, permitindo a realização de buscas de textos completos, em grandes volumes de dados e em tempo real.

![image](https://github.com/rdalmarco/datascience/assets/111667173/10e93e17-5ee3-4035-ab2a-418c18d09cb9)

## Mineração de Dados

* Processo de extrair conhecimento útil e compreensível a partir de grandes conjuntos de dados. Esse processo busca identificar padrões, tendências e correlações nos dados, e utilizar essas informações para criar modelos preditivos e tomar decisões baseadas em dados.

* A mineração de dados pode ser dividida em várias etapas, como seleção de dados, pré-processamento, transformação, mineração, avaliação e interpretação.

![image](https://github.com/rdalmarco/datascience/assets/111667173/d9d5f813-eca3-4694-9b6b-9f23095aa866)

## Fluxo de dados

*  São a maneira como as informações são transmitidas de uma fonte para outra em um sistema de coleta e processamento de dados. Eles descrevem o caminho que os dados percorrem desde a origem até o destino, e podem ser usados em diversas aplicações, incluindo análise de dados e tomada de decisões. 

*  Os fluxos de dados são importantes porque permitem a coleta, processamento e análise contínuos de dados em tempo real ou quase em tempo real.

* Os fluxos de dados são conhecidos como pipelines. Um pipeline de dados representa uma sequência pré-definida de tarefas de processamento de dados. Caso os dados não estejam carregados nas plataformas de dados, eles serão inseridos no início do pipeline. Os pipelines permitem que dados fluam de/para um Data Warehouse, um Data Lake, um banco de dados analítico, sistema datacêntrico qualquer ou mesmo sejam utilizados como elementos do processo de mineração de dados. 

Em geral, os pipelines de dados são compostos por três elementos principais: fonte de dados, tarefas de processamento de dados e destino para os dados, que pode ser referenciado como de coletor. 

* Exemplo de gráfico de fluxo de dados:
![image](https://github.com/rdalmarco/datascience/assets/111667173/036d9512-87e1-4fe1-8165-9e3fb5c1830a)

