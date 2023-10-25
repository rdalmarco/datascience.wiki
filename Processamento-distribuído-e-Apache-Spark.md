## De forma simples, o conceito de processamento distribuído se explica por: dado que um conjunto de dados é muito grande para ser processado por um nó (ou servidor) em isolado, podemos particioná-lo em vários conjuntos menores e processá-lo de maneira distribuída.

* Sistemas distribuídos são difíceis de desenhar e construir: é preciso lidar com falhas dos servidores e cuidadosamente implementar a divisão e coordenação de tarefas entre as máquinas independentes. E é aqui que entra o uso do Apache Spark.

* Algumas das funcionalidades do Spark: 
1. Uma plataforma para big data; 
2. Um framework para processamento de dados;
3. Uma ferramenta para análise de dados e machine learning unificada e
ultra-rápida;
4. O Spark é um sistema em código aberto;

* Podemos listar os seguintes casos de uso como bastante típicos do mundo Apache Spark:
1. Processar em paralelo grandes conjunto de dados.
2. Explorar e visualizar dados e forma interativa.
3. Construir, treinar e avaliar modelos de aprendizado de máquina.
4. Analisar redes sociais e grafos em geral.
5. Implementar pipelines de dados fim-a-fim a partir de fluxos de dados

## Diferença Spark e Hadoop:
![image](https://github.com/rdalmarco/datascience/assets/111667173/ed752613-7243-4a1a-aade-11bdfcfcfa4e)

* Pode ser observado que o Spark armazena os dados em memória, fazendo com que iterações repetitivas sobre o mesmo sejam mais ágeis, porém isso necessita abundância de ram nos servidores.
* O Hadoop armazena a cada loop os dados no HDFS (Hadoop Distributed File System), o que reduz drasticamente o uso de RAM, porém em casos de iteração repetitiva se torna bastante lento, considerando que em cada loop os dados tem que serem relidos do disco.
* Uma diferença importante entre o Hadoop e o Spark é que o Hadoop é projetado para lidar com aplicações em batch, isto é, que lê um conjunto de dados e o processa de uma única vez. O Spark, por sua vez, lida com dados em batch, streaming, que podem estar representados como grafos e suportar a construção de modelos de aprendizado de máquina.

## Arquitetura do Spark
*  O driver program: Esse é o main() de uma aplicação Spark, é responsável por orquestrar as operações paralelas executadas no cluster, comunicar com o gestor do cluster e agendar operações a serem executadas no mesmo e distribuir a alocação de recursos nos executores, que são os processos que de fato executam as tarefas, dentro dos nodos que chamamos de workers.

*  O gestor do cluster (cluster manager): É um serviço que gerencia e aloca recursos do cluster. Vários gestores de cluster podem ser “plugados” aqui: o gestor de cluster padrão do Spark ou outros, como o Hadoop YARN, Apache Mesos e Kubernetes.

*  Um conjunto de worker nodes: são nós do cluster que executa tarefas da aplicação Spark. O processo dentro do worker que executa a aplicação é chamado de executor.

## RDD

* O RDD é a principal estrutura de dados e abstração do Spark. RDD significa Resilient Distributed Dataset, (1) um conjunto de dados que é (2) distribuído no clustere (3) tolerante (resiliente) a falhas. Basicamente, o programador interage com uma estrutura de dados que, por debaixo dos panos, representa uma coleção de objetos que está particionada fisicamente no cluster, em potencialmente
dezenas ou milhares de nós. O programador, no entanto, não precisa conhecer como isso é feito; ele lida com uma estrutura de dados única e o fato de que os dados estão potencialmente particionados no cluster é transparente para ele. Mais formalmente, o RDD é uma abstração de memória distribuída que permite aos programadores executarem computações em memória em clusters de maneira tolerante a falhas.


