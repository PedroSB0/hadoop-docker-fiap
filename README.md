Cluster Hadoop com Docker - FIAP 🐘🐳
Este projeto consiste na implementação de um ecossistema Hadoop (HDFS e YARN) utilizando Docker. Ele foi desenvolvido como parte das atividades acadêmicas da FIAP, com base na estrutura fornecida pelo Prof. Leandro Romualdo, mas expandido com fluxos práticos de ingestão de dados e manipulação de arquivos via CLI.

🚀 Objetivo
Configurar um ambiente distribuído funcional para processamento de Big Data, permitindo o armazenamento de arquivos no HDFS e a preparação para execução de jobs MapReduce.

🛠️ Tecnologias Utilizadas
Hadoop 3.2.1: Framework para armazenamento e processamento distribuído.

Docker & Docker Compose: Para orquestração e isolamento dos serviços em containers.

Linux (Bash/Shell): Automação e manipulação do sistema de arquivos distribuído.

Git: Controle de versão e gestão do ciclo de vida do projeto.

🏗️ Estrutura do Cluster
O ambiente é composto pelos seguintes serviços integrados:

Namenode: O "cérebro" que gerencia o namespace e metadados do HDFS.

Datanode: Responsável por armazenar fisicamente os blocos de dados.

ResourceManager & NodeManager: Componentes do YARN para gestão de recursos e agendamento de tarefas.

HistoryServer: Armazena o histórico de execução de tarefas concluídas.

📂 Guia de Execução e Ingestão de Dados
1. Subindo o Ambiente
Certifique-se de estar na pasta do projeto e execute:

Bash
docker-compose up -d
2. Preparação e Movimentação de Arquivos (Host -> Container)
Para processar dados, é necessário mover os arquivos do Windows para o ambiente Linux isolado do Docker.
Neste laboratório, preparamos o código (WordCount.jar) e o dataset (input.txt):

Bash
# Transferindo o binário (JAR) e o dado (TXT) para o Namenode
docker cp submit/WordCount.jar namenode:/tmp
docker cp submit/input.txt namenode:/tmp
3. Persistência no HDFS (Ingestão)
Após mover para o container, os arquivos foram persistidos no Sistema de Arquivos Distribuído (HDFS):

Bash
# Acessando o shell do Namenode
docker exec -it namenode /bin/bash

# Criando diretório e carregando arquivos
hadoop fs -mkdir /fiap_on
hadoop fs -put /tmp/WordCount.jar /fiap_on
hadoop fs -put /tmp/input.txt /fiap_on

# Verificando a integridade dos dados e fator de replicação
hadoop fs -ls /fiap_on
🧠 Aprendizados Técnicos
Durante o desenvolvimento deste laboratório, foram consolidados os seguintes conceitos:

Infraestrutura como Código (IaC): Orquestração de serviços complexos via Docker Compose.

Administração de Dados: Gestão de volumes, permissões e movimentação de arquivos entre camadas de infraestrutura.

DevOps Workflow: Fluxo completo de desenvolvimento com Git, incluindo resolução de conflitos de merge e sincronização entre repositórios locais e remotos.

Resiliência de Dados: Entendimento prático de como o Hadoop replica blocos de dados para garantir alta disponibilidade.

🤝 Créditos
Este projeto foi desenvolvido seguindo as orientações e a estrutura base disponibilizada pelo Prof. Leandro Romualdo durante o curso de Data Science na FIAP.