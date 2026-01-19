# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

**Data:** 15/01/2026
**Empresa:** Abstergo Industries
**Responsável:** [Luiz Fernando Postingel Quirino]

## Introdução

Este documento detalha o processo de implementação de ferramentas de otimização de custos na infraestrutura de nuvem da Abstergo Industries. O projeto, conduzido pela equipe de engenharia de software, teve como objetivo principal a seleção e aplicação de três serviços da AWS capazes de gerar redução imediata nas despesas operacionais, mantendo a integridade dos serviços de backend e processamento de dados.

## Descrição do Projeto

O projeto foi estruturado em três etapas distintas, cada uma abordando uma camada crítica da infraestrutura, desde a computação até o armazenamento de dados.


## Etapa 1: Otimização de Computação

    Nome da ferramenta: Amazon EC2 Spot Instances

    Foco da ferramenta: Redução drástica de custos em capacidade computacional.

    Descrição de caso de uso: Substituição de instâncias On-Demand por instâncias Spot em ambientes de desenvolvimento, testes (CI/CD) e processamento de dados em lote (batch processing). Essa mudança permite aproveitar a capacidade ociosa da AWS com descontos que podem chegar a 90%, ideal para cargas de trabalho que suportam interrupções.

## Etapa 2: Armazenamento Inteligente

    Nome da ferramenta: Amazon S3 Intelligent-Tiering

    Foco da ferramenta: Otimização automática de custos de armazenamento de objetos.

    Descrição de caso de uso: Implementação em buckets S3 que armazenam logs e backups com padrões de acesso variáveis. O serviço monitora e move automaticamente os objetos entre camadas de acesso frequente e infrequente, garantindo a menor tarifa possível sem causar impacto na performance ou exigir gerenciamento manual.

## Etapa 3: Dimensionamento de Recursos (Rightsizing)

    Nome da ferramenta: AWS Compute Optimizer

    Foco da ferramenta: Análise e recomendação de recursos para evitar superprovisionamento.

    Descrição de caso de uso: Utilização de aprendizado de máquina para analisar o histórico de utilização de instâncias EC2, volumes EBS e funções Lambda. O serviço identifica recursos superdimensionados (over-provisioned) e recomenda tipos de instâncias ou configurações mais econômicas que atendam à demanda real da aplicação.
## Conclusão

A implementação destas ferramentas na Abstergo Industries resultou em uma arquitetura mais enxuta e financeiramente eficiente, alinhada aos princípios de Clean Architecture aplicados à infraestrutura. A redução de desperdícios com recursos ociosos e a automação do ciclo de vida dos dados aumentaram a eficiência operacional. Recomenda-se a manutenção contínua destas práticas e a revisão periódica das métricas de performance para garantir que a economia de custos não impacte a latência ou a disponibilidade dos serviços críticos.

## Anexos

Seguem anexados a este relatório o demonstrativo comparativo de custos entre instâncias On-Demand e Spot, a documentação técnica da configuração das classes de armazenamento S3 e o dashboard de recomendações gerado pelo Compute Optimizer.

    Relatório comparativo de custos (EC2 On-Demand vs. Spot)

    Documentação técnica da configuração do S3 Lifecycle

    Dashboard de recomendações do AWS Compute Optimizer

**Assinatura do Responsável pelo Projeto:**

---

Luiz Fernando Postingel Quirino
