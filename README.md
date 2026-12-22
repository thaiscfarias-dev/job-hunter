# Job Hunter

**Aplicação web serverless para monitoramento de vagas e notificações push.**

O Job Hunter identifica novas oportunidades em diferentes fontes de recrutamento, registra as vagas encontradas e envia notificações push quando uma oportunidade corresponde aos critérios configurados.

O projeto será desenvolvido com foco em **AWS desde o início**, arquitetura serverless e aprendizado prático dos serviços AWS.

> **Status:** planejamento e decisões arquiteturais iniciais  
> **Versão:** 0.3.0  
> **Objetivo principal:** reduzir o intervalo entre a publicação de uma vaga e o recebimento da notificação.

---

## 1. Objetivos do projeto

- Monitorar múltiplas fontes de vagas por APIs, feeds e páginas cujo acesso automatizado seja permitido.
- Detectar novas oportunidades com a menor latência possível.
- Permitir configurar e alterar os critérios de busca pelo painel, partindo dos filtros iniciais de áreas, cargos, senioridade e localização definidos neste README.
- Registrar a fonte, URL original, data de publicação (quando disponível) e primeira data/hora de detecção.
- Evitar registros e notificações duplicados entre plataformas.
- Enviar notificações push para Android e Windows sempre que uma vaga nova corresponder aos filtros.
- Disponibilizar painel web com vagas, filtros e histórico.
- Executar o monitoramento na AWS sem depender de um computador pessoal ligado.

**Regra de notificação:** toda vaga nova que corresponder aos filtros cadastrados gera uma notificação. Não haverá níveis de prioridade nem classificação por urgência.

**Meta inicial de frequência:** buscar detecção em até cinco minutos nas fontes que permitirem essa frequência, respeitando limites, políticas e disponibilidade de cada provedor. Isso é uma meta de projeto, não uma garantia para todas as fontes.

## 2. Decisões já definidas

| Tema | Decisão |
|---|---|
| Frontend | React + TypeScript + Vite |
| Aplicação instalável | PWA, Service Worker e Web Push |
| Backend | Python + FastAPI |
| Execução do backend | AWS Lambda |
| Exposição da API | Amazon API Gateway **HTTP API** |
| Hospedagem do frontend | Amazon S3 privado + Amazon CloudFront |
| Acesso do CloudFront ao S3 | Origin Access Control (OAC) |
| Banco de dados | Amazon DynamoDB |
| Agendamento | Amazon EventBridge Scheduler |
| Logs e métricas | Amazon CloudWatch |
| Filas | Amazon SQS, somente se a necessidade de desacoplamento justificar |
| Infraestrutura | Configuração manual pela AWS Management Console |
| Região AWS | Ainda precisa ser escolhida após comparar custo, latência e disponibilidade dos serviços |
| Custos | Priorizar baixo custo, mas aceitar pequenos custos recorrentes quando tecnicamente justificados |

### Configuração manual pela AWS Console

**Todas as configurações e criações de recursos AWS serão feitas manualmente pela AWS Management Console, passo a passo, para que a responsável pelo projeto aprenda os serviços e suas integrações.**

Não utilizar AWS SAM, CloudFormation, Terraform, CDK ou outra ferramenta de infraestrutura como código para criar a infraestrutura nesta etapa. A documentação deve explicar onde configurar cada recurso na Console, quais valores e permissões são necessários, como validar o funcionamento e como acompanhar os custos.

O código da aplicação continuará versionado no GitHub. A decisão de configurar a infraestrutura manualmente não impede o uso futuro de automações de testes ou build, mas nenhum pipeline de deploy está definido neste momento.

## 3. Arquitetura proposta

A arquitetura será serverless e orientada a eventos. O desenho abaixo representa o fluxo lógico planejado; os recursos serão criados manualmente e validados por etapas.

~~~text
                         USUÁRIA
                            |
                  React + TypeScript (PWA)
                            |
                     Amazon CloudFront
                       (HTTPS / OAC)
                            |
                 Amazon S3 privado
                  (frontend estático)

                  Frontend chama a API
                            |
                 Amazon API Gateway
                       HTTP API
                            |
                       AWS Lambda
                    FastAPI + Mangum
                            |
                       DynamoDB
              (vagas, fontes, filtros e push)


             Amazon EventBridge Scheduler
                            |
                       AWS Lambda
                       (workers)
                            |
                Conectores de fontes
                            |
            APIs / feeds / páginas permitidas
                            |
                Normalização e deduplicação
                            |
                       DynamoDB
                            |
                  Verificação dos filtros
                            |
                 Serviço de envio Web Push
                            |
              VAPID + Service Worker
                            |
                   Android e Windows

       Amazon CloudWatch: logs, métricas e alarmes
       Amazon SQS: opcional, se necessário
~~~

### Responsabilidade dos serviços

| Serviço | Responsabilidade |
|---|---|
| **Amazon S3** | Armazenar os arquivos estáticos gerados pelo build do frontend. O bucket deverá permanecer privado. |
| **Amazon CloudFront** | Distribuir o frontend por HTTPS e acessar o bucket privado por Origin Access Control (OAC). |
| **Amazon API Gateway HTTP API** | Expor os endpoints HTTP consumidos pelo frontend e encaminhar as chamadas para Lambda. |
| **AWS Lambda** | Executar a API e os workers de coleta sob demanda. |
| **Amazon DynamoDB** | Armazenar vagas, fontes, critérios de busca, histórico e inscrições push. |
| **Amazon EventBridge Scheduler** | Disparar os workers na frequência configurada para cada fonte. |
| **Amazon CloudWatch** | Centralizar logs, métricas e alarmes para diagnóstico e acompanhamento. |
| **Amazon SQS (opcional)** | Desacoplar etapas e absorver picos, caso o fluxo real demonstre essa necessidade. |
| **AWS IAM** | Controlar as permissões entre serviços com privilégio mínimo. |
| **AWS Systems Manager Parameter Store** | Guardar configurações e parâmetros; avaliar Secrets Manager quando houver segredos que justifiquem seus recursos e custo. |

Não adicionar serviços por conveniência ou moda. Cada componente adicional deve resolver uma necessidade real e ter custo e complexidade justificados.

## 4. Stack tecnológica

### Frontend

- **React:** construção da interface.
- **TypeScript:** tipagem estática.
- **Vite:** desenvolvimento e build.
- **CSS:** estilização da aplicação. A biblioteca adicional de estilos ainda não foi definida.
- **Identidade visual:** interface clara, limpa e profissional; usar branco e cinza muito claro como base, com rosa pastel suave apenas em pequenos detalhes. Evitar pink intenso e vinho. Textos em grafite e cores convencionais para estados (verde, amarelo e vermelho). A implementação deve manter os estilos centralizados para facilitar ajustes.
- **PWA:** instalação da aplicação em dispositivos compatíveis.
- **Service Worker + Web Push API:** recebimento de notificações em segundo plano.

### Backend e coletores

- **Python:** linguagem do backend e dos coletores.
- **FastAPI:** framework para construir a API HTTP, com validação de dados e documentação OpenAPI.
- **Mangum:** adaptador ASGI para executar FastAPI em AWS Lambda.
- **Pydantic:** validação e estruturação de dados.
- **Boto3:** integração Python com os serviços AWS.

FastAPI será usado na camada HTTP. Os coletores serão módulos independentes e poderão ser executados por funções Lambda próprias, sem precisar passar pela API web.

### Dados

- **Amazon DynamoDB:** banco NoSQL gerenciado, sem servidor de banco permanentemente ligado.
- A modelagem deverá considerar os padrões de consulta da aplicação, deduplicação e idempotência.
- Não adotar RDS ou outro banco relacional no MVP sem uma necessidade concreta.

## 5. Monitoramento das fontes de vagas

As fontes serão integradas por conectores independentes. Cada conector deverá implementar uma interface comum para buscar, normalizar e entregar oportunidades ao fluxo de processamento.

### Fontes a investigar

- Greenhouse
- Lever
- Ashby
- Workday
- Gupy
- Sólides
- Indeed
- InfoJobs
- Vagas.com
- Glassdoor
- Páginas oficiais de carreira das empresas
- Outras fontes que ofereçam APIs, feeds ou acesso automatizado permitido

A lista é uma lista de investigação, não uma promessa de integração. Disponibilidade de API, termos de uso, limites de requisição, cobertura e frequência permitida serão verificados antes da implementação.

### Estratégia para LinkedIn

O LinkedIn é uma fonte importante para descoberta de oportunidades, mas o projeto não dependerá de automação de navegação autenticada, raspagem não autorizada ou mecanismos para contornar controles de acesso.

Estratégia planejada:

- Investigar integrações oficiais e fornecedores autorizados que ofereçam dados licenciados.
- Monitorar, quando possível, o ATS ou a página de carreira da empresa que também publica a vaga no LinkedIn.
- Correlacionar oportunidades equivalentes usando empresa, título, localização e URLs.
- Guardar o link do LinkedIn quando a correspondência puder ser confirmada.

**Limitação conhecida:** não é possível garantir cobertura integral do LinkedIn nem detectar todas as publicações no instante em que aparecem sem acesso autorizado aos dados da plataforma. Alertas nativos do LinkedIn não serão tratados como mecanismo principal de tempo real.

## 6. Fluxo de processamento de uma vaga

1. O EventBridge Scheduler dispara um worker conforme a frequência configurada para a fonte.
2. O worker consulta a API, feed ou página cujo acesso automatizado seja permitido.
3. O conector converte o resultado para um formato interno padronizado.
4. O sistema verifica se a oportunidade já existe, inclusive por correspondência entre fontes.
5. A vaga inédita é persistida no DynamoDB com seus metadados e timestamps.
6. Os critérios configurados pela usuária são aplicados.
7. Se houver correspondência, o serviço envia a notificação Web Push.
8. A vaga aparece no painel web.

A notificação deve ser enviada assim que a vaga passar pelos filtros básicos. Qualquer enriquecimento futuro, inclusive análise por IA, ocorrerá depois e não poderá bloquear o alerta inicial. IA não é requisito do MVP.

## 7. Notificações push

As notificações serão implementadas com os padrões Web Push, VAPID e Service Worker.

- **Android:** instalação da PWA e permissão de notificações em navegador compatível.
- **Windows:** notificações do navegador compatível, com permissão concedida.
- As inscrições push dos dispositivos serão armazenadas no DynamoDB.
- O backend enviará a notificação quando uma nova vaga compatível for registrada.
- O sistema deverá tratar inscrições expiradas ou revogadas.

O recebimento depende do navegador, das permissões do sistema operacional e da conectividade do dispositivo. O site não precisa permanecer aberto, mas o suporte e o comportamento em segundo plano variam conforme navegador e plataforma.

## 8. Requisitos funcionais

- Cadastro e edição de critérios de busca.
- Cadastro e ativação/desativação de fontes.
- Coleta automática de oportunidades.
- Normalização de dados entre fontes.
- Deduplicação entre plataformas.
- Registro de data de publicação, quando fornecida pela fonte.
- Registro de data/hora da primeira detecção pelo Job Hunter.
- Notificação push para toda vaga nova compatível.
- Painel com lista, detalhes, filtros e links de candidatura.
- Histórico de vagas encontradas e candidaturas.
- Registro de falhas e última execução de cada conector.

### Critérios iniciais de busca confirmados

**Áreas e famílias de cargos:**

- **Cloud e infraestrutura:** Cloud Analyst/Engineer Jr, AWS Cloud Jr, Cloud Support, Analista de Infraestrutura Jr, Analista de Sistemas Jr e funções equivalentes de infraestrutura em nuvem.
- **Cybersecurity:** SOC Analyst N1, Analista de Segurança da Informação Jr, Cybersecurity Analyst Jr, IAM Analyst Jr, Vulnerability Management Jr, Cloud Security Analyst Jr e GRC Analyst Jr.
- **DevOps:** vagas júnior compatíveis com o perfil, sem exigir experiência incompatível com a senioridade anunciada.

A lista de títulos é inicial e deverá aceitar sinônimos em português e inglês. SOC deve permanecer explicitamente incluído nas buscas; não é uma trilha descartada.

**Senioridade e tipo de oportunidade:**

- Não buscar estágio nem trainee.
- Priorizar vagas júnior e oportunidades profissionais compatíveis com o perfil.
- Não excluir automaticamente uma vaga apenas porque o título não contém "Júnior"; avaliar descrição, responsabilidades e requisitos.

**Localização e modalidade:**

- Vagas presenciais: somente na cidade de São Paulo, SP.
- Vagas híbridas: somente na cidade de São Paulo, SP.
- Vagas remotas: aceitar qualquer localidade somente quando a oportunidade for explicitamente 100% remota.
- Vagas anunciadas como remotas, mas restritas a outro estado/país ou com encontros presenciais obrigatórios, não devem ser tratadas como elegíveis sem atender à regra acima.
- Quando a modalidade ou a localização não estiver clara, marcar como "a confirmar" em vez de presumir elegibilidade.

**Filtros configuráveis:** esses critérios deverão ser editáveis no painel futuramente. A configuração inicial não impede a usuária de adicionar ou desativar cargos e palavras-chave.

## 9. Requisitos não funcionais

- Arquitetura modular e serverless.
- Baixa latência entre detecção e notificação.
- Respeito aos limites e termos de uso das fontes.
- Proteção de credenciais e inscrições push.
- Privilégio mínimo nas permissões IAM.
- Logs úteis sem registrar dados pessoais desnecessários.
- Tratamento de falhas, repetição segura e idempotência.
- Observabilidade e controle de custos.
- Separação entre data de publicação informada pela fonte e horário de detecção pelo Job Hunter.

## 10. Custos e Free Tier

A conta AWS foi criada em **2026**. Não devemos assumir que ela tem direito ao Free Tier tradicional de 12 meses nem depender de créditos promocionais. A elegibilidade e os benefícios efetivamente disponíveis devem ser conferidos na página **Billing and Cost Management** da própria conta.

**Princípio financeiro:** planejar com base no preço normal dos serviços e tratar benefícios gratuitos ou créditos como redução eventual de custo, nunca como premissa para a arquitetura. Pequenos custos mensais são aceitáveis quando justificados.

### API Gateway

A escolha definida é **Amazon API Gateway HTTP API**, e não REST API.

- A cobrança é baseada principalmente no volume de chamadas e na transferência de dados, conforme a região.
- Não há mensalidade fixa obrigatória para manter uma HTTP API sem chamadas.
- Após o término de qualquer benefício temporário aplicável à conta, as chamadas passam a ser cobradas pelas tarifas normais da região.
- Não assumir que o primeiro milhão de chamadas continuará gratuito após o período promocional.
- O preço de referência de uma região não deve ser aplicado automaticamente a outra. Comparar especialmente **sa-east-1 (São Paulo)** e **us-east-1 (Norte da Virgínia)** antes de escolher a região.

### Controles obrigatórios de custo

Antes de criar recursos que possam gerar cobrança:

1. Consultar a página de preços do serviço e a região selecionada.
2. Estimar o custo esperado na AWS Pricing Calculator.
3. Configurar AWS Budgets e alertas de faturamento.
4. Acompanhar o Cost Explorer.
5. Definir retenção adequada dos logs do CloudWatch.
6. Revisar recursos e consumo periodicamente.

**Importante:** AWS Budgets e alertas notificam sobre gastos, mas não interrompem automaticamente os serviços. Serviços gratuitos também podem gerar custos indiretos ou cobranças quando os limites são excedidos.

### Referências oficiais

- [AWS Free Tier](https://aws.amazon.com/free/)
- [AWS Billing and Cost Management](https://console.aws.amazon.com/billing/)
- [AWS Pricing Calculator](https://calculator.aws/)
- [Amazon API Gateway – preços](https://aws.amazon.com/api-gateway/pricing/)
- [Amazon S3 – preços](https://aws.amazon.com/s3/pricing/)
- [Amazon CloudFront – preços](https://aws.amazon.com/cloudfront/pricing/)
- [AWS Lambda – preços](https://aws.amazon.com/lambda/pricing/)
- [Amazon DynamoDB – preços](https://aws.amazon.com/dynamodb/pricing/)
- [Amazon EventBridge – preços](https://aws.amazon.com/eventbridge/pricing/)
- [Amazon CloudWatch – preços](https://aws.amazon.com/cloudwatch/pricing/)

## 11. Guia de configuração manual da AWS

A infraestrutura será criada e configurada pela AWS Management Console. A sequência abaixo é a ordem de trabalho planejada, não uma indicação de que os recursos já existem.

1. **Preparação da conta:** confirmar região, verificar benefícios disponíveis, ativar MFA e revisar usuários, roles e permissões.
2. **Controle de custos:** criar orçamento e alertas no AWS Budgets; conhecer o Cost Explorer.
3. **DynamoDB:** definir modelo de dados, chaves, índices e política de capacidade antes de criar as tabelas.
4. **IAM:** criar roles específicas para API, workers e demais serviços, sempre com privilégio mínimo.
5. **Lambda:** preparar funções, runtime Python, variáveis de ambiente, roles e configurações.
6. **API Gateway HTTP API:** criar rotas, integração com Lambda, CORS e controles de acesso.
7. **EventBridge Scheduler:** configurar agendamentos e permissões de invocação dos workers.
8. **CloudWatch:** configurar logs, retenção, métricas e alarmes.
9. **S3:** criar bucket privado para os arquivos estáticos do frontend.
10. **CloudFront:** configurar distribuição HTTPS e Origin Access Control para acesso privado ao S3.
11. **PWA e Web Push:** configurar domínio, Service Worker, VAPID e persistência das inscrições.
12. **Validação ponta a ponta:** testar coleta, persistência, deduplicação, filtros e entrega de push.

A ordem poderá ser ajustada quando dependências técnicas forem detalhadas. Cada etapa deverá ter um registro de configuração, critérios de validação e observações de custo antes de avançar.

## 12. Estrutura planejada do repositório

~~~text
job-hunter/
├── frontend/
│   ├── public/
│   │   ├── manifest.webmanifest
│   │   └── icons/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── hooks/
│   │   └── types/
│   └── package.json
│
├── backend/
│   ├── app/
│   │   ├── api/
│   │   ├── core/
│   │   ├── models/
│   │   ├── repositories/
│   │   ├── services/
│   │   └── main.py
│   ├── workers/
│   ├── collectors/
│   │   ├── base.py
│   │   └── sources/
│   └── requirements.txt
│
├── docs/
│   ├── architecture.md
│   ├── aws-console-setup.md
│   ├── data-sources.md
│   ├── decisions.md
│   └── operations-and-costs.md
│
├── tests/
├── .env.example
├── .gitignore
└── README.md
~~~

A estrutura é uma proposta inicial e poderá evoluir conforme os componentes forem implementados. A pasta docs/ deverá guardar instruções detalhadas que complementem este README, especialmente o passo a passo da AWS Console.

## 13. Roadmap

### Planejamento e preparação
- [ ] Confirmar região AWS após comparar custos e serviços disponíveis.
- [ ] Conferir os benefícios Free Tier disponíveis na conta.
- [ ] Definir convenções de código, ambientes e estratégia de configuração.
- [ ] Detalhar modelo de dados e critérios de deduplicação.

### Fundação AWS manual
- [ ] Configurar MFA, IAM e orçamento pela Console.
- [ ] Criar tabelas DynamoDB pela Console.
- [ ] Criar roles e funções Lambda pela Console.
- [ ] Criar API Gateway HTTP API pela Console.
- [ ] Configurar EventBridge Scheduler pela Console.
- [ ] Configurar CloudWatch pela Console.
- [ ] Criar bucket S3 privado e distribuição CloudFront com OAC pela Console.

### Primeiro fluxo de vagas
- [ ] Criar frontend React + TypeScript + Vite.
- [ ] Criar backend Python + FastAPI.
- [ ] Definir modelo padronizado de oportunidade.
- [ ] Implementar primeiro conector de fonte pública/permitida.
- [ ] Persistir oportunidades no DynamoDB.
- [ ] Implementar deduplicação e idempotência.
- [ ] Registrar timestamps de publicação e detecção.

### Notificações e painel
- [ ] Criar PWA e Service Worker.
- [ ] Implementar inscrição Web Push com VAPID.
- [ ] Persistir inscrições por dispositivo.
- [ ] Enviar push após correspondência com os filtros.
- [ ] Testar Android e Windows.
- [ ] Criar painel e filtros configuráveis.
- [ ] Exibir detalhes, links de candidatura e histórico.

### Expansão e otimização
- [ ] Adicionar novos conectores permitidos.
- [ ] Melhorar correlação de vagas entre fontes.
- [ ] Avaliar fornecedores autorizados de dados.
- [ ] Avaliar SQS se o volume ou desacoplamento justificar.
- [ ] Avaliar recursos de IA sem atrasar notificações.
- [ ] Revisar custos, segurança e confiabilidade.

## 14. Segurança e privacidade

- Não versionar arquivos .env, tokens, chaves VAPID privadas ou credenciais AWS.
- Utilizar IAM Roles para comunicação entre serviços AWS.
- Armazenar parâmetros e segredos de acordo com sua sensibilidade.
- Coletar apenas os dados necessários para o funcionamento.
- Respeitar termos de uso, limites de requisição e controles de acesso das fontes.
- Não automatizar candidaturas nem ações na conta pessoal da usuária nesta versão.
- Não implementar scraping não autorizado ou mecanismos para contornar proteções de plataformas.

## 15. Princípios de desenvolvimento

1. **Aprendizado prático:** configurar a infraestrutura manualmente pela AWS Console e documentar o que cada serviço faz.
2. **AWS-first:** projetar para serviços gerenciados da AWS.
3. **Serverless-first:** evitar servidores permanentemente ligados quando execução sob demanda resolver.
4. **Custo consciente:** estimar e monitorar custos usando preços normais, sem depender de créditos.
5. **Modularidade:** cada fonte deve ser um conector independente.
6. **Idempotência:** uma vaga não deve gerar registros ou alertas duplicados.
7. **Velocidade:** análise adicional nunca deve atrasar a notificação inicial.
8. **Transparência:** registrar origem e horário de detecção, sem confundir com a data real de publicação.
9. **Segurança:** não contornar restrições de plataformas nem expor credenciais.
10. **Decisões explícitas:** não transformar sugestões ou hipóteses em decisões sem alinhamento.

---

## 16. Registro de decisões e pendências

### Decisões confirmadas

- Frontend React + TypeScript + Vite.
- Backend Python + FastAPI, executado em Lambda.
- API Gateway HTTP API.
- Frontend estático em S3 privado, distribuído por CloudFront com OAC.
- DynamoDB como banco inicial.
- EventBridge Scheduler para agendamento.
- CloudWatch para logs e métricas.
- SQS somente se houver necessidade comprovada.
- Configuração manual de toda a infraestrutura pela AWS Console para fins de aprendizado.
- Notificações Web Push para Android e Windows.
- Toda vaga que corresponder aos filtros deve notificar, sem níveis de prioridade.
- Critérios iniciais de busca definidos: Cloud/Infraestrutura e Cybersecurity, incluindo SOC N1, IAM, GRC e gestão de vulnerabilidades; DevOps júnior compatível.
- Não buscar estágio nem trainee.
- Presencial e híbrido somente na cidade de São Paulo, SP; remoto somente quando for explicitamente 100% remoto, sem restrição geográfica incompatível.
- Identidade visual da aplicação em tons de rosa.
- Não depender de scraping não autorizado do LinkedIn.
- Aceitar pequenos custos recorrentes quando tecnicamente justificados.

### Pendências, não decisões

- Região AWS definitiva.
- Refinar palavras-chave, sinônimos e pesos de compatibilidade dos critérios iniciais de busca.
- Primeiras fontes a integrar.
- Modelo definitivo das tabelas DynamoDB.
- Estratégia de autenticação do painel e da API.
- Domínio da aplicação.
- Biblioteca de estilos do frontend e paleta final de tons de rosa.
- Necessidade real de SQS.
- Estratégia de CI/CD, caso venha a ser necessária.

### Como usar este README em futuras conversas

Este arquivo é a referência central do projeto. Antes de propor mudanças de arquitetura ou iniciar uma implementação:

1. Ler este README e verificar as decisões confirmadas.
2. Distinguir decisões confirmadas de pendências.
3. Não reintroduzir ferramentas de infraestrutura como código: a configuração AWS é manual pela Console.
4. Não inventar áreas de interesse ou fontes já aprovadas.
5. Atualizar este documento quando uma decisão for tomada ou alterada.
6. Explicar impactos de custo, segurança e operação antes de recomendar mudanças relevantes.

**Próximo marco:** concluir o planejamento da região e dos custos e, em seguida, iniciar a configuração manual da conta AWS pela Console, começando por segurança e controle de custos.
