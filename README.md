# Resumo Simples: Servicos AWS (AWS2)

## SNS e SQS (Mensageria)

### Amazon SNS (Simple Notification Service)
O **SNS** e um servico de publicacao e notificacao. Ele segue o modelo **pub/sub** (publicador/assinante).

Como funciona:
- um produtor publica uma mensagem em um topico SNS;
- varios assinantes podem receber essa mensagem ao mesmo tempo;
- os destinos podem ser SQS, Lambda, HTTP/S, e-mail, entre outros.

Uso comum:
- enviar alertas;
- distribuir eventos para varios sistemas;
- desacoplar sistemas que precisam reagir ao mesmo evento.

### Amazon SQS (Simple Queue Service)
O **SQS** e um servico de filas de mensagens. Ele permite que sistemas troquem mensagens de forma assicrona.

Como funciona:
- um sistema produtor envia mensagens para a fila;
- outro sistema consumidor processa essas mensagens quando estiver disponivel;
- isso reduz dependencia direta entre os sistemas.

Tipos principais de fila:
- **Standard**: alta escala, ordem nao garantida em 100% dos casos, possibilidade de duplicidade.
- **FIFO**: preserva ordem e evita duplicidade, ideal quando sequencia e consistencia sao essenciais.

Uso comum:
- processamento em background;
- integracao entre microsservicos;
- absorver picos de carga com mais estabilidade.

## AWS Lambda
O **AWS Lambda** e um servico de computacao serverless para executar codigo sem gerenciar servidores.

Conceitos principais:
- a execucao ocorre por **evento** (ex.: upload no S3, mensagem no SQS, chamada HTTP);
- voce paga pelo tempo de execucao e quantidade de invocacoes;
- escala automaticamente conforme a demanda.

Uso comum:
- automacoes;
- APIs com Amazon API Gateway;
- processamento de arquivos e eventos em tempo real.

## ECS e EKS (Orquestracao de Containers)

### Amazon ECS (Elastic Container Service)
O **ECS** e o servico nativo da AWS para orquestrar containers.

Conceitos principais:
- organiza containers em **tasks** e **services**;
- pode usar **Fargate** (sem gerenciar servidores) ou EC2 (com mais controle);
- integracao nativa com servicos AWS.

Uso comum:
- aplicacoes em containers com operacao simplificada;
- workloads que precisam escalar com facilidade na AWS.

### Amazon EKS (Elastic Kubernetes Service)
O **EKS** e o servico gerenciado de Kubernetes da AWS.

Conceitos principais:
- usa o padrao Kubernetes para deploy e orquestracao;
- facilita administrar cluster Kubernetes com alta disponibilidade;
- permite portabilidade para equipes que ja usam Kubernetes.

Uso comum:
- plataformas de microsservicos em Kubernetes;
- ambientes multi-time com padroes avancados de orquestracao.

## Resumo Final
- **SNS**: distribuicao de mensagens para varios assinantes.
- **SQS**: fila para comunicacao assincrona e desacoplada.
- **Lambda**: execucao de codigo orientada a eventos, sem servidor.
- **ECS**: orquestracao de containers com experiencia AWS nativa.
- **EKS**: orquestracao com Kubernetes gerenciado.

### Aluno: Luiz Gustavo Dacome Damas
