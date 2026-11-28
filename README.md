#####

<div align="center">
<br><br>

<img src="https://user-images.githubusercontent.com/40738499/168456236-ce8aac11-ddb7-4dbb-a540-00c39e10927b.png" width="220" alt="Instituto Federal do Maranhão">

<br><br><br>

**INSTITUTO FEDERAL DE EDUCAÇÃO, CIÊNCIA E TECNOLOGIA DO MARANHÃO**

**DEPARTAMENTO DE COMPUTAÇÃO**

**BACHARELADO EM SISTEMAS DE INFORMAÇÃO**

<br><br><br><br>

#### DOCUMENTO DE ARQUITETURA E PESQUISA TECNOLÓGICA

# SISMF AI PLATFORM

### INTELLIGENT RAILWAY SYSTEMS

**From Railway Operations to Intelligent Railway Systems.**

Data Engineering • Generative AI • RAG • Reliable Data Pipelines • Python

<br><br><br><br>

<table align="center">
<tr>
<td align="center" width="50%">
<a href="https://www.linkedin.com/in/yullano90/">
<img src="https://avatars.githubusercontent.com/u/40738499?v=4" width="120" alt="Yullano Santos">
<br>
<strong>Yullano Santos</strong>
</a>
<br>
<sub>AI Data Engineering</sub>
</td>
<td align="center" width="50%">
<a href="https://br.linkedin.com/in/danieljr">
<strong>Prof. Dr. Daniel Lima Gomes Jr.</strong>
</a>
<br>
<sub>Departamento de Computação</sub>
<br>
<sub>Instituto Federal do Maranhão</sub>
</td>
</tr>
</table>

<br><br><br>

##### VERSÃO 1.1.0 • NOVEMBRO 2026

**SÃO LUÍS, MARANHÃO – BRASIL**

</div>

* * *

### FICHA TÉCNICA

## Identificação do Projeto

**Nome:** SISMF AI Platform

**Denominação:** Intelligent Railway Systems

**Natureza:** Projeto independente de pesquisa, desenvolvimento e experimentação tecnológica, base prática da monografia de graduação.

**Área principal:** Sistemas de Informação.

**Domínios tecnológicos:**

- Data Engineering
- Generative AI e RAG
- Confiabilidade e Alta Disponibilidade de Dados
- Streaming e Mensageria
- Agentic Systems (fase posterior)

**Linguagem principal:** Python.

## Equipe e Referência Acadêmica

**Responsável pelo desenvolvimento:**

Yullano Santos • AI Data Engineering

**Referência acadêmica:**

Prof. Dr. Daniel Lima Gomes Jr. • Departamento de Computação / IFMA

## Controle de Versões

| Release/Versão | Local | Data | Observação |
|---|---|---|---|
| v1.0.0 | São Luís - MA | Novembro de 2026 | Primeira proposta (inclui engenharia de software em C#/.NET) |
| v1.1.0 | São Luís - MA | Novembro de 2026 | Redesenho: foco em Engenharia de Dados e IA, em Python |

## Público-Alvo

Este documento apresenta a proposta tecnológica, os objetivos, os fundamentos arquiteturais e as linhas de pesquisa do SISMF AI Platform.

A iniciativa contempla estudos e experimentações em Engenharia de Dados e Inteligência Artificial, com o domínio ferroviário como contexto de aplicação.

* * *

### SUMÁRIO

1. INTRODUÇÃO
2. OBJETIVOS DO PROJETO
3. PILARES TECNOLÓGICOS
4. ARQUITETURA CONCEITUAL
5. CONTEXTO E CONHECIMENTO FERROVIÁRIO
6. REFERÊNCIAS INTERNACIONAIS E ESCALABILIDADE
7. ENGENHARIA DE DADOS, QUALIDADE E CONFIABILIDADE
8. TECNOLOGIAS E ECOSSISTEMAS
9. ROADMAP
10. RESULTADOS ESPERADOS
11. NATUREZA E INDEPENDÊNCIA DO PROJETO
12. CONSIDERAÇÕES FINAIS

* * *

### INTRODUÇÃO

## Apresentação

O **SISMF AI Platform** é uma iniciativa independente de pesquisa, desenvolvimento e experimentação tecnológica voltada à convergência entre **Engenharia de Dados** e **Inteligência Artificial** aplicada ao contexto ferroviário.

A proposta é construir uma plataforma modular e escalável que recupere conhecimento com **RAG** sobre uma infraestrutura de dados **confiável, de qualidade e altamente disponível**.

## Motivação

Ambientes ferroviários têm complexidade operacional, grande volume de documentos técnicos, gestão de ativos, manutenção, logística e muitos sistemas que precisam conversar entre si.

Esse conhecimento costuma ficar espalhado e difícil de consultar. O projeto estuda como organizá-lo e torná-lo acessível por meio de pipelines de dados bem construídos e IA generativa, considerando não uma ferrovia específica, mas diferentes modelos de operação e infraestrutura.

* * *

### CAPÍTULO I - OBJETIVOS DO PROJETO

## Objetivo Geral

Projetar, implementar e avaliar uma plataforma experimental de inteligência ferroviária, baseada em engenharia de dados e inteligência artificial, com capacidade de adaptação a diferentes contextos e operações ferroviárias.

## Objetivos Específicos

- Construir pipelines de ingestão e transformação de dados estruturados e não estruturados.
- Aplicar a Arquitetura Medalhão (Bronze, Silver, Gold) em um Data Lakehouse.
- Implementar validação de qualidade, governança e catalogação de dados.
- Experimentar mensageria e streaming (RabbitMQ e Apache Kafka) como espinha dorsal da ingestão.
- Garantir confiabilidade e alta disponibilidade (replicação, failover, RPO/RTO).
- Construir uma base de conhecimento especializada no domínio ferroviário.
- Implementar e avaliar soluções RAG, com embeddings e bancos de dados vetoriais.
- Expor a plataforma por APIs em Python.
- Implementar observabilidade de pipelines e de aplicações de IA.
- Documentar decisões arquiteturais, experimentos e resultados.

**Fase posterior:** exploração de sistemas agênticos sobre a base já consolidada.

* * *

### CAPÍTULO II - PILARES TECNOLÓGICOS

## 2.1. DATA ENGINEERING

Responsável por ingestão, transformação, armazenamento e disponibilização dos dados.

**Principais áreas de estudo:**

- ETL e ELT.
- Ingestão batch e streaming.
- Data Lake, Data Warehouse e Data Lakehouse.
- Arquitetura Medalhão e formatos de tabela (Delta Lake, Iceberg), Parquet.
- Qualidade, validação, governança e catalogação.
- Orquestração de pipelines e processamento distribuído.
- Mensageria e filas: RabbitMQ, Apache Kafka, idempotência, retries e dead letter queues.
- Monitoramento e observabilidade.

## 2.2. CONFIABILIDADE E ALTA DISPONIBILIDADE

Tratada como parte do sistema, e não como detalhe de infraestrutura.

**Principais áreas de estudo:**

- Eliminação de pontos únicos de falha.
- RPO, RTO, MTTR e MTBF.
- Replicação, failover e failback.
- Testes de falha e recuperação.
- Segurança e governança: controle de acesso, mascaramento de dados sensíveis e auditoria.

## 2.3. GENERATIVE AI E RAG

IA generativa como camada de recuperação de conhecimento e geração de respostas contextualizadas, sempre com fonte.

**Principais áreas de estudo:**

- Pipelines de dados não estruturados para LLMs (carga, limpeza, chunking).
- Embeddings e bancos de dados vetoriais.
- Busca híbrida, reranking e cache semântico.
- Variações de RAG (RAG clássico, GraphRAG, Agentic RAG).
- Avaliação de respostas.
- Guardrails, segurança e governança de aplicações de IA.

## 2.4. SERVING E INTEGRAÇÃO

- APIs em Python (FastAPI), validação de dados e programação assíncrona.
- Model serving, streaming de respostas e controle de custo e latência.
- Processamento em background com filas.

## 2.5. AGENTIC SYSTEMS (fase posterior)

Agentes, tool calling, memória, human-in-the-loop e rastreabilidade de execução. Entram depois que a camada de dados e o RAG estiverem sólidos.

* * *

### CAPÍTULO III - ARQUITETURA CONCEITUAL

## 3.1. Visão Geral

A arquitetura integra fontes de dados, ingestão, plataforma de dados e camadas de IA. Cada componente evolui de forma independente (design "Lego"): componentes em repositórios próprios, com um repositório global de releases e `docker-compose`.

## 3.2. Camadas de Prioridade

| Camada | Papel | Conteúdo |
|--------|-------|----------|
| **L0** | Fundação | Docker Compose, armazenamento de objetos, configuração, segredos |
| **L1** | Dados | Mensageria, ingestão, Medalhão (Bronze/Silver/Gold), qualidade, catálogo |
| **L2** | Recuperação | Embeddings, banco vetorial, pipeline RAG, avaliação |
| **L3** | Consumo | API, interface, observabilidade, (futuro) agentes |

## 3.3. Diagrama da Arquitetura

```mermaid
flowchart TD
    A["RAILWAY DATA SOURCES"]
    B["MESSAGING (RabbitMQ / Kafka)"]
    C["INGESTION + QUALITY GATES"]
    D["DATA LAKEHOUSE (Bronze / Silver / Gold)"]
    E["EMBEDDINGS + VECTOR DB"]
    F["RAG PIPELINE"]
    G["API + INTERFACES"]
    H["AGENTS (future phase)"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G -.-> H

    S["SECURITY"]
    GV["GOVERNANCE"]
    O["OBSERVABILITY"]
    R["RELIABILITY / HA"]

    S -.-> D
    S -.-> F
    GV -.-> C
    GV -.-> D
    O -.-> B
    O -.-> C
    O -.-> F
    R -.-> B
    R -.-> D
    R -.-> E
```

## 3.4. Fontes de Dados

- Documentos técnicos e publicações científicas.
- Estudos de caso e documentações ferroviárias públicas.
- Dados sintéticos de manutenção, ativos e materiais.
- Bases de conhecimento externas.

## 3.5. Mensageria

Fila de trabalho (RabbitMQ) para tarefas de ingestão, com retry e dead letter queue, e log de eventos (Kafka) para reprocessamento e auditoria. Os dois serão estudados e comparados atrás de uma mesma interface.

## 3.6. Data Platform

Data Lakehouse com Arquitetura Medalhão, qualidade validada entre camadas, catálogo de dados e controle de acesso.

## 3.7. Camada de IA

Embeddings, banco vetorial, recuperação (com busca híbrida e reranking) e geração com citação de fonte.

## 3.8. Consumo

API em Python, interface de consulta e dashboard de observabilidade.

## 3.9. Preocupações Transversais

Segurança, governança, observabilidade e confiabilidade acompanham todas as camadas.

* * *

### CAPÍTULO IV - CONTEXTO E CONHECIMENTO FERROVIÁRIO

## 4.1. Domínio de Aplicação

O domínio ferroviário é o contexto de aplicação e experimentação:

- Gestão de materiais e suprimentos.
- Manutenção ferroviária e gestão de ativos.
- Monitoramento operacional.
- Planejamento e logística.
- Indicadores de desempenho.
- Análise de eventos e ocorrências.
- Gestão de informações técnicas.

## 4.2. Construção da Base de Conhecimento

A base de conhecimento reúne fontes públicas, acadêmicas e devidamente autorizadas:

- Artigos científicos e publicações técnicas.
- Estudos de caso e documentações ferroviárias.
- Pesquisas sobre infraestrutura, operação, manutenção e logística.
- Referências internacionais do setor.

Esse material é processado pelos pipelines de engenharia de dados e serve de fonte para o RAG.

* * *

### CAPÍTULO V - REFERÊNCIAS INTERNACIONAIS E ESCALABILIDADE

## 5.1. Ferrovia Transiberiana como Referência de Pesquisa

Uma das principais referências de pesquisa é a **Ferrovia Transiberiana**, reconhecida como a maior linha ferroviária contínua do mundo, com aproximadamente 9.288 km entre Moscou e Vladivostok.

A escolha está ligada à ambição arquitetural do projeto: estudar infraestrutura, logística, operação, manutenção e gestão em grande escala.

## 5.2. Arquitetura Orientada à Adaptabilidade

A plataforma não deve ficar presa a uma única ferrovia ou modelo operacional. Princípios adotados:

- Arquitetura modular e baixo acoplamento.
- Parametrização de regras e processos.
- Interoperabilidade entre sistemas.
- Separação entre regras de negócio e infraestrutura.
- Escalabilidade de processamento e armazenamento.

**O princípio central é projetar considerando diferentes realidades ferroviárias desde a concepção da arquitetura.**

## 5.3. Escopo da Referência Internacional

A Transiberiana é referência de pesquisa. Não há integração operacional prevista com essa ferrovia.

* * *

### CAPÍTULO VI - ENGENHARIA DE DADOS, QUALIDADE E CONFIABILIDADE

## 6.1. Qualidade de Dados

- Validação entre camadas do Medalhão.
- Pipelines idempotentes.
- Versionamento de dados e time travel.
- Evolução segura de schema.

## 6.2. Segurança e Governança

- Controle de acesso por função (RBAC) e menor privilégio.
- Mascaramento de dados sensíveis.
- Auditoria de acessos.
- Gerenciamento de credenciais.

## 6.3. Observabilidade

- Logging estruturado e auditoria em JSONL.
- Métricas de ingestão e de recuperação.
- Rastreabilidade de operações.
- Dashboard de observabilidade.

## 6.4. Confiabilidade

- Replicação e failover (armazenamento, banco vetorial, mensageria).
- Testes de falha: com nós fora do ar, a leitura e a escrita continuam?
- Circuit breaker e fallback de LLM.
- Medição de RPO, RTO e MTTR.

* * *

### CAPÍTULO VII - TECNOLOGIAS E ECOSSISTEMAS

Os ecossistemas abaixo são candidatos para estudo e experimentação. A escolha final é feita durante o desenvolvimento.

| Domínio | Tecnologias e ecossistemas |
|---|---|
| Linguagem principal | Python |
| Execução local | Docker Compose |
| Mensageria / streaming | RabbitMQ e Apache Kafka |
| Processamento | Apache Spark |
| Armazenamento | MinIO (S3-compatível), Parquet, Delta Lake ou Iceberg |
| Orquestração | A definir |
| Embeddings e banco vetorial | A definir |
| RAG | Busca híbrida, reranking, cache semântico |
| APIs | FastAPI |
| Observabilidade | Logs, métricas e tracing |
| Versionamento | Git e GitHub |

* * *

### CAPÍTULO VIII - ROADMAP

- [ ] Definir corpus e critérios de avaliação
- [ ] **L0:** Docker Compose base com armazenamento de objetos
- [ ] **L1:** ingestão com fila (RabbitMQ) e Medalhão com quality gates
- [ ] **L2:** RAG mínimo funcionando de ponta a ponta (baseline)
- [ ] Avaliação do baseline
- [ ] Melhorias (chunking, busca híbrida, reranking) e nova avaliação
- [ ] Kafka plugado na mesma interface e comparação com RabbitMQ
- [ ] Testes de falha e alta disponibilidade
- [ ] **L3:** API e observabilidade
- [ ] GETTING STARTED
- [ ] Release v0.1
- [ ] (Fase posterior) agentes

* * *

### CAPÍTULO IX - RESULTADOS ESPERADOS

1. Arquitetura de referência para plataformas de dados e IA no contexto ferroviário.
2. Pipelines de Engenharia de Dados com quality gates.
3. Data Lakehouse organizado em Medalhão.
4. Comparação medida entre RabbitMQ e Kafka na ingestão.
5. Base de conhecimento especializada no domínio ferroviário.
6. Solução RAG avaliada (baseline versus melhorias).
7. Testes de alta disponibilidade e recuperação documentados.
8. Documentação técnica e arquitetural reproduzível.

* * *

### CAPÍTULO X - NATUREZA E INDEPENDÊNCIA DO PROJETO

O SISMF AI Platform é uma iniciativa independente, de caráter educacional, experimental e tecnológico.

O projeto não representa uma plataforma oficial de qualquer empresa, instituição ou organização ferroviária, nem constitui uma continuação institucional de sistemas corporativos anteriormente desenvolvidos.

Seu desenvolvimento deverá utilizar exclusivamente código original, dados públicos, sintéticos ou devidamente autorizados e tecnologias utilizadas conforme suas respectivas licenças.

Não serão incorporados códigos proprietários, documentos internos, credenciais, informações confidenciais ou ativos intelectuais de ambientes corporativos anteriores sem autorização expressa dos respectivos titulares.

A utilização da denominação SISMF deverá respeitar os direitos de propriedade intelectual e eventuais direitos de terceiros relacionados ao nome.

## 10.1. Referência Acadêmica

A identificação de perfis acadêmicos e institucionais neste documento possui caráter informativo e de contextualização acadêmica.

Sua apresentação não implica, por si só, orientação formal, coautoria, supervisão, participação institucional ou vínculo oficial com o desenvolvimento do projeto.

A utilização de nomes e imagens deverá respeitar as autorizações e os direitos aplicáveis.

* * *

### CONSIDERAÇÕES FINAIS

O SISMF AI Platform propõe explorar a convergência entre Engenharia de Dados e Inteligência Artificial para investigar soluções aplicadas a ambientes ferroviários, com foco em dados confiáveis, recuperação de conhecimento com RAG e arquitetura modular.

A evolução da plataforma em C#/.NET, que fazia parte da proposta v1.0.0, passa a ser uma trilha de estudo separada e não integra o escopo desta pesquisa.

**From Railway Operations to Intelligent Railway Systems.**

* * *

<div align="center">

**SISMF AI PLATFORM**

**INTELLIGENT RAILWAY SYSTEMS**

Data Engineering • Generative AI • RAG • Python

**2026**

</div>
