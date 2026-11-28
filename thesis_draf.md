# SISMF AI Platform: Recuperação de Informação com RAG sobre uma Infraestrutura de Engenharia de Dados Confiável no Contexto Ferroviário

**Autor:** Yullano Santos
**Curso:** Bacharelado em Sistemas de Informação, IFMA
**Orientação técnica:** Prof. Dr. Daniel Lima Gomes Jr.
**Local e ano:** São Luís, MA, 2027 (previsão)

> Rascunho em Markdown. A versão final será migrada para Word seguindo a ABNT.

---

## Resumo

*(Escrever por último: contexto, problema, método, resultados e conclusão, em 150 a 250 palavras.)*

**Palavras-chave:** engenharia de dados; RAG; recuperação de informação; data lakehouse; confiabilidade; domínio ferroviário.

---

## 1 Introdução

### 1.1 Contexto

Organizações ferroviárias acumulam conhecimento em documentos técnicos, registros de manutenção, dados de ativos e sistemas operacionais diversos. Esse conhecimento é difícil de consultar de forma rápida e confiável. Modelos de linguagem ajudam, mas sozinhos respondem sem base nos dados da organização e podem gerar informação incorreta.

O RAG (Retrieval-Augmented Generation) reduz esse problema ao recuperar trechos relevantes da base de conhecimento antes de gerar a resposta. A qualidade do resultado, porém, depende diretamente da qualidade, da rastreabilidade e da disponibilidade dos dados que alimentam o índice. É aí que a Engenharia de Dados entra.

### 1.2 Problema de pesquisa

Como construir e avaliar uma plataforma RAG em que a confiabilidade da camada de dados (qualidade, rastreabilidade e disponibilidade) seja tratada como parte do sistema, e de que forma as escolhas de engenharia de dados influenciam a qualidade das respostas?

### 1.3 Justificativa

- A maior parte do material sobre RAG foca no modelo. Este trabalho foca na infraestrutura de dados que o sustenta.
- O domínio ferroviário oferece um contexto realista de documentos técnicos, manutenção e logística.
- O resultado é um projeto aberto e reproduzível, útil como material de estudo.

### 1.4 Delimitação do escopo

**Dentro do escopo:** ingestão, mensageria, Data Lakehouse (Medalhão), qualidade de dados, embeddings, banco vetorial, RAG, avaliação, alta disponibilidade e observabilidade, tudo em Python.

**Fora do escopo:** desenvolvimento em C#/.NET (trilha de estudo separada), sistemas agênticos (trabalho futuro) e integração operacional com qualquer ferrovia real.

### 1.5 Estrutura do trabalho

*(Descrever os capítulos ao final da escrita.)*

---

## 2 Objetivos

### 2.1 Objetivo geral

Projetar, implementar e avaliar uma plataforma RAG em Python, apoiada por uma infraestrutura de engenharia de dados confiável, aplicada a uma base de conhecimento do domínio ferroviário.

### 2.2 Objetivos específicos

1. Definir a arquitetura em camadas (L0 a L3) e o design modular da plataforma.
2. Implementar a ingestão com mensageria (RabbitMQ e Kafka) e quality gates sobre a Arquitetura Medalhão.
3. Construir a base de conhecimento ferroviária a partir de fontes públicas, acadêmicas e sintéticas.
4. Implementar o pipeline RAG (embeddings, banco vetorial, recuperação e geração com citação de fonte).
5. Avaliar o sistema comparando um baseline com melhorias incrementais.
6. Comparar RabbitMQ e Kafka como espinha dorsal da ingestão.
7. Testar alta disponibilidade e recuperação após falhas.
8. Documentar o projeto de forma reproduzível (Docker Compose, releases e GETTING STARTED).

---

## 3 Fundamentação Teórica

### 3.1 Recuperação de informação e RAG
Conceitos de recuperação, RAG clássico, GraphRAG e Agentic RAG.

### 3.2 Embeddings e bancos de dados vetoriais
Representação vetorial, similaridade (cosseno), índices aproximados (como HNSW) e alta disponibilidade em bancos vetoriais.

### 3.3 Pipelines de dados para LLMs
Carga, limpeza e chunking de dados não estruturados. Estratégias de chunking (recursivo com overlap, semântico).

### 3.4 Data Lakehouse e Arquitetura Medalhão
Data Lake, Data Warehouse, Lakehouse, camadas Bronze/Silver/Gold, formatos de tabela (Delta Lake, Iceberg), Parquet, versionamento e time travel.

### 3.5 Qualidade, governança e segurança de dados
Validação, catálogo, RBAC, mascaramento e auditoria.

### 3.6 Mensageria e streaming
Padrão producer-consumer, filas de trabalho, log de eventos, garantias de entrega (at-least-once, exactly-once), idempotência, retries e dead letter queues. RabbitMQ e Apache Kafka.

### 3.7 Confiabilidade e alta disponibilidade
SPOF, RPO, RTO, MTTR, MTBF, replicação, failover, circuit breaker e testes de falha.

### 3.8 Avaliação de sistemas RAG
Métricas de recuperação e de qualidade das respostas.

### 3.9 Trabalhos relacionados
*(Levantar durante a revisão bibliográfica.)*

---

## 4 Metodologia

### 4.1 Tipo de pesquisa
Pesquisa aplicada com desenvolvimento de artefato e avaliação experimental.

### 4.2 Abordagem
Construir primeiro um baseline simples e ponta a ponta, e então aplicar melhorias uma a uma, medindo o efeito de cada uma contra o baseline.

### 4.3 Corpus
Documentos técnicos e científicos ferroviários de fontes públicas, acadêmicas ou autorizadas, mais dados sintéticos de manutenção, ativos e materiais. O recorte exato do corpus (quantidade, idioma, fontes) será fechado antes da fase de avaliação.

### 4.4 Arquitetura e ferramentas
Camadas L0 a L3, design em módulos independentes e distribuição via Docker Compose. Ferramentas candidatas: Python, RabbitMQ, Kafka, Spark, MinIO, Delta Lake ou Iceberg, FastAPI. Banco vetorial e orquestrador a definir.

### 4.5 Experimentos

| ID | Pergunta | Variável | Comparação |
|----|----------|----------|------------|
| E1 | O chunking afeta a qualidade da recuperação? | Estratégia de chunking e overlap | Fixo vs. recursivo vs. semântico |
| E2 | Quality gates melhoram as respostas? | Filtros de qualidade na ingestão | Com vs. sem validação |
| E3 | Busca híbrida e reranking ajudam? | Estratégia de recuperação | Vetorial vs. híbrida vs. híbrida + reranking |
| E4 | Qual mensageria sustenta melhor a ingestão? | Broker | RabbitMQ vs. Kafka (vazão, recuperação, reprocessamento) |
| E5 | O sistema sobrevive a falhas? | Falha injetada | Queda de nós de armazenamento, banco vetorial e broker (RPO/RTO) |

### 4.6 Métricas
- **Recuperação:** recall@k e MRR, sobre um conjunto de perguntas com respostas de referência.
- **Geração:** fidelidade da resposta às fontes recuperadas.
- **Pipeline:** vazão, taxa de falha, tempo de recuperação após falha, tempo de reprocessamento.
- **Custo e latência:** tempo de resposta e efeito do cache semântico.

*(Lista de métricas inicial, ajustável com o orientador.)*

---

## 5 Desenvolvimento

### 5.1 L0: Fundação
Docker Compose, armazenamento de objetos, configuração e segredos.

### 5.2 L1: Dados
Mensageria, ingestão idempotente, camadas Bronze/Silver/Gold, quality gates e catálogo.

### 5.3 L2: Recuperação
Embeddings, banco vetorial, pipeline RAG e avaliação.

### 5.4 L3: Consumo
API em Python, interface e dashboard de observabilidade.

---

## 6 Resultados e Discussão

### 6.1 Resultados dos experimentos E1 a E5
### 6.2 Confiabilidade e disponibilidade
### 6.3 Limitações
### 6.4 Ameaças à validade

---

## 7 Conclusão

### 7.1 Contribuições
### 7.2 Trabalhos futuros
Sistemas agênticos sobre a base consolidada, ampliação do corpus e novos cenários ferroviários.

---

## Cronograma

| Fase | Entrega | Prazo |
|------|---------|-------|
| 1 | Corpus e conjunto de perguntas de avaliação | A definir |
| 2 | L0 e L1 (ingestão com RabbitMQ e Medalhão) | A definir |
| 3 | Baseline RAG (L2) | A definir |
| 4 | Experimentos E1 a E3 | A definir |
| 5 | Kafka e experimento E4 | A definir |
| 6 | Testes de falha (E5) e L3 | A definir |
| 7 | Escrita final e formatação ABNT | A definir |

## Referências

*A preencher durante a revisão bibliográfica (ABNT).*

## Apêndices

- A: Roteiro de instalação (GETTING STARTED)
- B: Repositórios e releases
- C: Conjunto de perguntas de avaliação

---

### Pendências

- [ ] Fechar o recorte do corpus
- [ ] Montar o conjunto de perguntas de avaliação
- [ ] Escolher banco vetorial e orquestrador
- [ ] Alinhar métricas e experimentos com o orientador
- [ ] Preencher cronograma com datas reais
- [ ] Levantar referências
