!!!Projeto em progresso (ainda nao finalizado), sigo aprendendo cada dia!!!

# Cluster Hadoop com Docker - FIAP

Este projeto consiste na implementação de um ecossistema **Hadoop** (HDFS e YARN) utilizando **Docker**. Ele foi desenvolvido como parte das atividades acadêmicas da **FIAP**, com base na estrutura fornecida pelo Prof. Leandro Romualdo.

## 🚀 Objetivo
Configurar um ambiente distribuído funcional para processamento de Big Data, permitindo o armazenamento de arquivos no HDFS e a execução de jobs MapReduce.

## 🛠️ Tecnologias Utilizadas
* **Hadoop 3.2.1**: Framework para armazenamento e processamento distribuído.
* **Docker & Docker Compose**: Para orquestração dos containers.
* **Linux (Debian/Bash)**: Comandos para manipulação do sistema de arquivos distribuído.

## 🏗️ Estrutura do Cluster
O ambiente é composto pelos seguintes serviços:
* **Namenode**: Gerencia o namespace do HDFS.
* **Datanode**: Armazena os blocos de dados.
* **Resourcemanager & Nodemanager**: Componentes do YARN para gestão de recursos.
* **Historyserver**: Armazena o histórico de execução de tarefas.

## 📂 Primeiros Passos
Para subir o ambiente:
```bash
docker-compose up -d













## 🤝 Créditos
Este projeto foi desenvolvido seguindo as orientações e a estrutura base disponibilizada pelo **Prof. Leandro Romualdo** durante o curso de Data Science na **FIAP**.
