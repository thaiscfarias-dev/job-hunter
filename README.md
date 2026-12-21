# Job Hunter

**Aplicação web serverless para monitoramento de vagas e notificações push.**

O Job Hunter identifica novas oportunidades em diferentes fontes de recrutamento, registra as vagas encontradas e envia notificações push quando uma oportunidade corresponde aos critérios configurados.

O projeto será desenvolvido com foco em **AWS desde o início**, priorizando arquitetura serverless, baixo custo operacional, serviços com franquias gratuitas e componentes desacoplados.

> **Status:** planejamento / arquitetura inicial  
> **Versão:** 0.1.0  
> **Objetivo:** reduzir o intervalo entre a publicação de uma vaga e o recebimento da notificação.

---

## Objetivos

- Monitorar fontes de vagas por APIs, feeds e páginas com acesso automatizável permitido.
- Detectar oportunidades novas com a menor latência possível.
- Permitir configurar os critérios de busca no painel.
- Registrar fonte, URL original, data de publicação (quando disponível) e primeira data/hora de detecção.
- Evitar registros e notificações duplicados entre plataformas.
- Enviar push para Android e Windows sempre que uma vaga corresponder aos filtros.
- Disponibilizar painel web com busca, filtros e histórico.
- Executar o monitoramento na AWS sem depender de um computador pessoal ligado.

**Regra de notificação:** toda vaga nova que corresponder aos filtros cadastrados gera uma notificação. Não haverá níveis de prioridade nem classificação de vagas.

## Arquitetura proposta

A arquitetura será serverless e orientada a eventos. Os componentes poderão ser implantados e escalados separadamente.

~~~text
                         USUÁRIA
                            |
                 React + TypeScript (PWA)
                            |
                     Amazon CloudFront
                            |
                       Amazon S3
                    (frontend estático)

                            |
                      Amazon API Gateway
                            |
                      AWS Lambda
                    (API em Python)
                            |
                       DynamoDB
              (vagas, fontes, filtros e push)

Amazon EventBridge Scheduler
              |
              v
        AWS Lambda - Workers
              |
      Conectores de fontes de vagas
              |
    APIs / feeds / páginas permitidas
              |
        Normalização e deduplicação
              |
       DynamoDB + serviço de push
              |
       Web Push (VAPID + Service Worker)
              |
         Android e Windows
~~~

### Componentes AWS

| Serviço | Responsabilidade | Estratégia de custo |
|---|---|---|
| **AWS Lambda** | Executar API e coletores Python sob demanda | Priorizar a franquia gratuita mensal |
| **Amazon API Gateway** | Expor endpoints HTTP para o frontend | Verificar modalidade e franquia da conta |
| **Amazon DynamoDB** | Armazenar vagas, fontes, filtros e inscrições push | Começar com capacidade provisionada dentro da franquia aplicável |
| **Amazon EventBridge Scheduler** | Disparar verificações periódicas | Aproveitar a franquia gratuita de invocações |
| **Amazon S3** | Armazenar os arquivos estáticos do frontend | Usar armazenamento elegível gratuito |
| **Amazon CloudFront** | Distribuir o frontend via HTTPS | Avaliar o plano gratuito disponível na conta |
| **Amazon CloudWatch** | Logs, métricas e diagnóstico | Controlar retenção e volume de logs |
| **AWS IAM** | Permissões entre serviços | Aplicar privilégio mínimo |
| **AWS Systems Manager Parameter Store** | Guardar configurações e parâmetros | Preferir parâmetros Standard quando aplicável |

A arquitetura poderá incorporar outros serviços AWS quando houver necessidade comprovada. Não adicionaremos serviços apenas por adicionar: cada componente precisa resolver um problema real e justificar seu custo e complexidade.

### Estratégia de baixo custo

A prioridade é aproveitar os serviços e franquias gratuitas disponíveis na conta AWS, sem assumir que toda utilização será gratuita.

A AWS possui diferentes modalidades de Free Tier. Para novas contas, a oferta atual pode incluir créditos promocionais por período limitado e acesso a serviços com franquias mensais permanentes. Elegibilidade, limites, região e condições variam por serviço e tipo de conta.

Antes de ativar qualquer recurso, vamos verificar sua elegibilidade e estimar o custo. Também vamos configurar controles de orçamento, alertas de faturamento e limites de uso sempre que disponíveis.

Referências oficiais:
- [AWS Free Tier](https://aws.amazon.com/free/)
- [AWS Lambda – preços](https://aws.amazon.com/lambda/pricing/)
- [Amazon DynamoDB – preços](https://aws.amazon.com/dynamodb/pricing/)
- [Amazon EventBridge – preços](https://aws.amazon.com/eventbridge/pricing/)
- [Amazon CloudFront – preços e planos](https://aws.amazon.com/cloudfront/pricing/)

## Stack tecnológica

### Frontend

- **React** — biblioteca para construção da interface.
- **TypeScript** — tipagem estática para JavaScript.
- **Vite** — ferramenta de desenvolvimento e build.
- **CSS** — estilos da aplicação; Tailwind CSS poderá ser adotado para acelerar a construção da interface.
- **PWA (Progressive Web App)** — instalação da aplicação e suporte a recursos de navegador.
- **Service Worker + Web Push API** — recebimento de notificações em segundo plano.

### Backend e automação

- **Python** — linguagem dos coletores e da lógica de negócio.
- **FastAPI** — framework Python para construir a API HTTP.
- **Mangum** — adaptador para executar a aplicação ASGI do FastAPI em AWS Lambda.
- **Pydantic** — validação e estruturação de dados.
- **Boto3** — integração Python com serviços AWS.
- **AWS Lambda** — execução serverless da API e dos workers.

FastAPI será utilizado na camada HTTP. Os coletores serão módulos independentes e poderão ser executados por funções Lambda próprias, sem precisar passar pela API web.

### Dados e infraestrutura como código

- **Amazon DynamoDB** — banco NoSQL gerenciado.
- **AWS SAM** — definição e implantação dos recursos serverless.
- **AWS CloudFormation** — provisionamento dos recursos gerenciados pelo SAM.
- **GitHub Actions** — automação de testes e pipeline de CI/CD, respeitando os limites gratuitos do GitHub.

A escolha do DynamoDB é intencional: ele evita manter um servidor de banco de dados ligado e combina bem com o padrão de acesso desta aplicação. Se os requisitos de consulta crescerem, a modelagem será revisada antes de adicionar outro banco.

## Monitoramento das fontes de vagas

As fontes serão integradas por conectores independentes. Cada conector deverá implementar uma interface comum para buscar, normalizar e entregar oportunidades ao fluxo de processamento.

### Fontes a investigar

- Greenhouse
- Lever
- Ashby
- Gupy
- Sólides
- Indeed
- InfoJobs
- Vagas.com
- Glassdoor
- Páginas oficiais de carreira das empresas
- Outras fontes que ofereçam APIs, feeds ou acesso automatizado permitido

A disponibilidade de API, os termos de uso, os limites de requisição e a cobertura de cada fonte serão verificados antes da implementação.

### LinkedIn

O LinkedIn é uma fonte importante para descoberta de oportunidades, mas o projeto não dependerá de automação de navegação autenticada, raspagem não autorizada ou mecanismos para contornar controles de acesso.

A estratégia será:
- Investigar integrações oficiais e fornecedores autorizados.
- Monitorar, quando possível, o ATS ou a página de carreira da empresa que também publica a vaga no LinkedIn.
- Correlacionar oportunidades equivalentes usando empresa, título, localização e URL.
- Guardar o link do LinkedIn somente quando a correspondência puder ser confirmada.

**Limitação conhecida:** não é possível garantir cobertura integral do LinkedIn nem detectar todas as publicações no instante em que aparecem sem acesso autorizado aos dados da plataforma.

## Fluxo de processamento de uma vaga

1. O EventBridge Scheduler dispara um worker conforme a frequência configurada para a fonte.
2. O worker consulta a API, feed ou página permitida.
3. O conector converte o resultado para um formato interno padronizado.
4. O sistema verifica se a oportunidade já existe, inclusive por correspondência entre fontes.
5. A vaga inédita é persistida no DynamoDB com seus metadados e timestamps.
6. Os critérios configurados são aplicados.
7. Se houver correspondência, o serviço envia a notificação Web Push.
8. A vaga aparece no painel web.

A notificação será enviada assim que a vaga passar pelos filtros básicos. Qualquer enriquecimento futuro, inclusive análise por IA, ocorrerá depois e não poderá bloquear o alerta inicial.

## Notificações push

As notificações serão implementadas com os padrões Web Push, VAPID e Service Worker.

- **Android:** instalação da PWA e permissão de notificações no navegador compatível.
- **Windows:** notificações do navegador compatível, com permissão concedida.
- As inscrições push dos dispositivos serão armazenadas no DynamoDB.
- O backend enviará a notificação quando uma nova vaga compatível for registrada.
- O sistema deverá tratar inscrições expiradas ou revogadas.

O recebimento depende do navegador, das permissões do sistema operacional e da conectividade do dispositivo. O site não precisa permanecer aberto, mas o suporte e o comportamento em segundo plano variam conforme navegador e plataforma.

## Requisitos funcionais

- Cadastro e edição de critérios de busca.
- Cadastro e ativação/desativação de fontes.
- Coleta automática de oportunidades.
- Normalização de dados entre fontes.
- Deduplicação entre plataformas.
- Registro de data de publicação, quando fornecida pela fonte.
- Registro de data/hora da primeira detecção pelo Job Hunter.
- Notificação push para toda vaga compatível.
- Painel com lista, detalhes, filtros e links de candidatura.
- Histórico de vagas encontradas e candidaturas.
- Registro de falhas e última execução de cada conector.

## Requisitos não funcionais

- Arquitetura modular e serverless.
- Baixa latência entre detecção e notificação.
- Respeito aos limites e termos de uso das fontes.
- Proteção de credenciais e inscrições push.
- Privilégio mínimo nas permissões IAM.
- Logs úteis sem registrar dados pessoais desnecessários.
- Tratamento de falhas, repetição segura e idempotência.
- Controle de custos e observabilidade.

## Estrutura planejada do repositório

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
├── infrastructure/
│   ├── template.yaml
│   └── policies/
│
├── tests/
├── docs/
│   ├── architecture.md
│   ├── data-sources.md
│   ├── decisions.md
│   └── deployment.md
│
├── .env.example
├── .gitignore
└── README.md
~~~

A estrutura é uma proposta inicial e poderá evoluir conforme os componentes forem implementados.

## Roadmap

### Fase 1 — Fundação
- [ ] Definir arquitetura e convenções do projeto.
- [ ] Criar frontend React + TypeScript + Vite.
- [ ] Criar backend Python + FastAPI.
- [ ] Criar infraestrutura inicial com AWS SAM.
- [ ] Configurar ambiente local e testes.

### Fase 2 — Primeiro fluxo de vagas
- [ ] Definir modelo padronizado de oportunidade.
- [ ] Implementar primeiro conector de fonte pública.
- [ ] Persistir oportunidades no DynamoDB.
- [ ] Implementar deduplicação e idempotência.
- [ ] Registrar timestamps de publicação e detecção.

### Fase 3 — Notificações
- [ ] Criar PWA e Service Worker.
- [ ] Implementar inscrição Web Push com VAPID.
- [ ] Persistir inscrições por dispositivo.
- [ ] Enviar push após correspondência com os filtros.
- [ ] Testar Android e Windows.

### Fase 4 — Monitoramento automático
- [ ] Configurar EventBridge Scheduler.
- [ ] Executar coletores em Lambda.
- [ ] Implementar controle de frequência por fonte.
- [ ] Registrar métricas, erros e última execução.

### Fase 5 — Painel web
- [ ] Criar dashboard.
- [ ] Implementar filtros configuráveis.
- [ ] Exibir detalhes e links de candidatura.
- [ ] Implementar histórico de oportunidades e candidaturas.

### Fase 6 — Deploy e otimização AWS
- [ ] Publicar frontend no S3 e CloudFront.
- [ ] Implantar API e workers.
- [ ] Configurar IAM com privilégio mínimo.
- [ ] Configurar alertas de custo e faturamento.
- [ ] Documentar deploy e recuperação.

### Fase 7 — Expansão
- [ ] Adicionar novos conectores.
- [ ] Melhorar correlação de vagas entre fontes.
- [ ] Avaliar fornecedores autorizados de dados.
- [ ] Avaliar recursos de IA sem atrasar notificações.

## Segurança e privacidade

- Não versionar arquivos .env, tokens, chaves VAPID privadas ou credenciais AWS.
- Utilizar IAM Roles para comunicação entre serviços AWS.
- Armazenar parâmetros e segredos de acordo com sua sensibilidade e custo.
- Coletar apenas os dados necessários para o funcionamento.
- Respeitar termos de uso, limites de requisição e controles de acesso das fontes.
- Não automatizar candidaturas nem ações na conta pessoal da usuária nesta versão.

## Princípios de desenvolvimento

1. AWS-first: projetar para os serviços gerenciados da AWS desde o início.
2. Serverless-first: evitar servidores permanentemente ligados quando uma função sob demanda resolver.
3. Free-tier-aware: priorizar franquias gratuitas, verificar elegibilidade e monitorar custos.
4. Modularidade: cada fonte deve ser um conector independente.
5. Idempotência: uma vaga não deve gerar registros ou alertas duplicados.
6. Velocidade: análise adicional nunca deve atrasar a notificação inicial.
7. Transparência: registrar origem e horário de detecção, sem confundir com a data real de publicação.
8. Segurança: não contornar restrições de plataformas nem expor credenciais.

---

**Próximo marco:** implementar a fundação AWS serverless e o primeiro conector de vagas, validando o fluxo completo até a persistência no DynamoDB.
