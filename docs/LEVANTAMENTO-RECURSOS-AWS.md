# Levantamento de recursos AWS — Mario Game

Data: 1º de dezembro de 2026. Base: código e templates deste repositório; nenhuma consulta à conta AWS foi realizada.

## O que o app exige

O jogo é uma aplicação estática de HTML, JavaScript, CSS, imagens, fontes e áudio. O contêiner atual usa Nginx na porta 8080 e responde `GET /health`. Não há API, banco de dados, armazenamento persistente, segredos de aplicação ou chamadas AWS feitas pelo jogo. A execução local da imagem foi validada, inclusive o health check.

Há duas formas razoáveis de hospedá-lo. **S3 + CloudFront** atende aos requisitos funcionais com menos componentes e custo operacional. **ECS Fargate + ALB** reproduz a arquitetura já codificada no repositório e deve ser escolhida se o objetivo inclui praticar contêineres, rede privada, balanceamento e autoscaling. O inventário abaixo detalha essa segunda opção.

## Inventário para a arquitetura existente: ECS Fargate + ALB

| Área | Recursos | Quantidade inicial | Finalidade / configuração no repositório |
| --- | --- | ---: | --- |
| Provisionamento | Stacks AWS CloudFormation | 2 | Uma stack de rede/ALB e outra de ECS; a segunda importa saídas da primeira. |
| Rede | VPC | 1 | CIDR `10.0.0.0/16`, DNS habilitado. |
| Rede | Subnets públicas | 2 | Uma por zona de disponibilidade, para o ALB e NAT Gateways. |
| Rede | Subnets privadas | 2 | Uma por zona, para tasks Fargate sem IP público. |
| Rede | Internet Gateway | 1 | Entrada e saída das subnets públicas. |
| Rede | NAT Gateways + Elastic IPs | 2 + 2 | Saída à internet das tasks privadas, inclusive para obter imagens e enviar logs/traces. São itens importantes de custo fixo e tráfego. |
| Rede | Route tables e associações | 3 tabelas | Uma pública e duas privadas, cada privada com rota para seu NAT. |
| Segurança | Security groups | 2 | ALB recebe HTTP 80 e permite 443; tasks recebem TCP 8080 apenas do security group do ALB. |
| Entrada HTTP | Application Load Balancer | 1 | Público, distribuído entre as duas subnets públicas. |
| Entrada HTTP | Listener + target group | 1 + 1 | Listener HTTP 80 encaminha para targets IP na porta 8080; health check em `/health`. |
| Imagem | Repositório Amazon ECR | 1 | Guarda a imagem Nginx do jogo; criado pelo `scripts/deploy.sh`, fora do CloudFormation. |
| Execução | Cluster ECS | 1 | Container Insights habilitado. |
| Execução | Task definition + serviço ECS Fargate | 1 + 1 | `DesiredCount=2`, task com 512 CPU units e 1024 MiB; serviço nas subnets privadas. |
| Permissões | IAM task execution role + task role | 2 | Execution role para pull do ECR e logs; task role só é necessária se algum contêiner chamar APIs AWS, como o daemon X-Ray. |
| Logs | CloudWatch Logs log group | 1 | `/ecs/mario-game-<ambiente>`, retenção de 7 dias. |
| Escala | Application Auto Scaling target + policies | 1 + 2 | Faixa de 1 a 10 tasks; alvos de CPU 70% e memória 80%. |
| Observabilidade | Sidecar X-Ray | 1 por task | Está na task definition, mas a coleta real de traces deve ser validada; cabeçalhos e logs Nginx, por si só, não enviam segmentos ao X-Ray. |

**Fluxo:** navegador → ALB público → target group → tasks Nginx nas subnets privadas → arquivos estáticos. Tasks usam NAT para alcançar serviços externos da AWS na configuração atual.

### Recursos condicionais ou recomendados

| Recurso | Quando incluir |
| --- | --- |
| ACM certificate + listener HTTPS 443 + redirecionamento de 80 para 443 | Para HTTPS com domínio próprio. A regra 443 no security group já existe, mas não há listener 443 nem certificado no template. |
| Route 53 hosted zone + registro alias | Se o projeto precisar de domínio próprio. É possível testar inicialmente pelo DNS do ALB, via HTTP. |
| CloudWatch alarms e dashboard | Para alertas de targets sem saúde, falhas de tasks e erros HTTP. Container Insights e logs já geram métricas/dados, com cobrança própria. |
| VPC endpoints para ECR API, ECR Docker, S3 e CloudWatch Logs | Se a meta for reduzir ou remover NAT. É preciso conferir todos os destinos usados pela task e pelo X-Ray antes de retirar a rota de saída. Endpoints também têm custo. |
| S3 para access logs do ALB | Se houver exigência de auditoria de requisições; o template atual desabilita esses logs. |
| AWS WAF | Somente se houver requisito de proteção adicional para acesso público. |
| Pipeline de CI/CD | Se builds e deploys precisarem ser automatizados; hoje o script faz build e push a partir da máquina local. |

## Alternativa enxuta para o jogo estático

Para publicar apenas o jogo, sem o requisito de ECS, usar **1 bucket S3 privado + 1 distribuição CloudFront com Origin Access Control**. Acrescentar **1 certificado ACM em `us-east-1`** e **DNS Route 53** apenas se houver domínio próprio; configurar o CloudFront para HTTPS. Publicar os arquivos de `app/` no bucket. Essa opção dispensa VPC, NAT, ALB, ECR, ECS e IAM de execução de tasks. O endpoint `/health` do Nginx deixa de existir; a monitoração pode consultar um objeto estático ou a URL pública.

## Pontos a resolver antes de usar o deploy existente

1. `scripts/deploy.sh` passa `ImageUri`, enquanto `cloudformation/ecs/ecs-cluster.yaml` exige `ECRImageURI`. Corrigir o nome do parâmetro; caso contrário, a stack não usará a imagem publicada como esperado.
2. O script lê a saída `LoadBalancerURL`, mas a stack de infraestrutura exporta `ApplicationLoadBalancerURL`. Corrigir a consulta para que a verificação de saúde use a URL real.
3. O health check da task definition usa `localhost:8080`, que resolveu para IPv6 no teste local, enquanto o Nginx ouviu em IPv4. Alinhar com o Dockerfile corrigido: `127.0.0.1:8080`.
4. O serviço usa `LaunchType: FARGATE`; a estratégia de capacity providers FARGATE/FARGATE_SPOT declarada no cluster não é aplicada ao serviço. Para usar Spot, definir estratégia no serviço, avaliando tolerância a interrupções.
5. Validar CPU e memória da task com o sidecar X-Ray. A definição reserva 256 MiB para o daemon dentro do total de 1024 MiB; esse consumo reduz a margem disponível ao Nginx. Para esta aplicação estática, avaliar se o sidecar é necessário.
6. As variáveis de ambiente de X-Ray e os cabeçalhos de trace não demonstram instrumentação completa do Nginx. Validar segmentos no serviço X-Ray antes de declarar tracing funcional.
7. O template só oferece HTTP 80. Planejar HTTPS antes de uso público com domínio próprio.
8. O script fixa região `us-east-1`, profile `bedhock` e nome do repositório ECR. Tornar esses valores configuráveis para outra conta/ambiente; confirmar permissões IAM para CloudFormation, EC2/VPC, ELB, ECS, ECR, Logs, IAM e Application Auto Scaling.
9. O script não propaga falha quando o health check do ALB não passa após 30 tentativas, e continua imprimindo sucesso. Ajustar o retorno antes de usar em automação.

## Custos e decisão

Na opção ECS, os principais custos recorrentes são **2 NAT Gateways e seu tráfego, ALB, tasks Fargate, logs/Container Insights e armazenamento ECR**. O autoscaling pode aumentar o número de tasks até 10. X-Ray pode adicionar cobrança por traces. Valores dependem de região, horas, tráfego e retenção; estimar no AWS Pricing Calculator antes do deploy. Não há necessidade de RDS, DynamoDB, ElastiCache, EFS, SQS ou Lambda para o funcionamento atual do jogo.

**Decisão sugerida:** S3 + CloudFront para publicar o jogo com o menor conjunto de recursos; ECS + ALB se o exercício exige explicitamente contêineres e infraestrutura de rede na AWS. Nenhuma infraestrutura foi criada por este levantamento.
