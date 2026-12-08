# 📖 Conceitos de Observabilidade

Glossário vivo de termos e palavras-chave. Cada termo traz uma explicação curta; a ideia é crescer este arquivo a cada estudo.

## Índice

1. [Fundamentos](#1-fundamentos)
2. [Os sinais de telemetria](#2-os-sinais-de-telemetria)
3. [Métricas](#3-métricas)
4. [Tracing distribuído](#4-tracing-distribuído)
5. [Logs](#5-logs)
6. [Metodologias (Golden Signals, RED, USE)](#6-metodologias)
7. [Confiabilidade e SRE](#7-confiabilidade-e-sre)
8. [Alertas e incidentes](#8-alertas-e-incidentes)
9. [OpenTelemetry](#9-opentelemetry)
10. [Prometheus e Grafana](#10-prometheus-e-grafana)
11. [Zabbix](#11-zabbix)
12. [Protheus](#12-protheus)
13. [Tipos de monitoramento](#13-tipos-de-monitoramento)

---

## 1. Fundamentos

| Termo | Significado |
|-------|-------------|
| **Observabilidade** | Capacidade de entender o estado interno de um sistema a partir dos dados que ele emite (telemetria). Responde ao "por que isso está acontecendo?", inclusive para problemas que ninguém previu. |
| **Monitoramento** | Coleta, visualização e alerta sobre sinais já conhecidos e definidos antes. Responde ao "o que está errado?". É a base sobre a qual a observabilidade se apoia. |
| **Telemetria** | Conjunto de dados que um sistema emite sobre si mesmo: métricas, logs e traces (e, mais recentemente, profiles). |
| **Instrumentação** | Ato de fazer a aplicação ou infraestrutura emitir telemetria, seja por código, bibliotecas ou agentes. |
| **Unknown unknowns** | Problemas que você não previu e para os quais não criou alerta. Observabilidade boa permite investigá-los explorando os dados. |
| **Known unknowns** | Problemas que você sabe que podem ocorrer e já monitora (ex.: disco cheio). |
| **Stack de observabilidade** | Conjunto de ferramentas que coletam, armazenam, consultam e visualizam a telemetria. |
| **Backend de observabilidade** | Onde a telemetria é armazenada e consultada (Prometheus, Elasticsearch, Tempo, Dynatrace etc.). |

## 2. Os sinais de telemetria

| Termo | Significado |
|-------|-------------|
| **Métricas** | Valores numéricos medidos ao longo do tempo (CPU, requisições por segundo). Baratas de armazenar e ótimas para tendências e alertas. |
| **Logs** | Registros de eventos com data e hora, em texto ou estruturados. Dão detalhe do que aconteceu em um momento específico. |
| **Traces** | Registro do caminho completo de uma requisição passando por vários serviços. Mostram onde o tempo foi gasto. |
| **Profiles** | Perfis de execução (CPU, memória) ao nível de função de código. Considerado o "quarto sinal". |
| **Evento** | Registro de algo discreto que aconteceu (deploy, reinício, mudança de configuração). |
| **Correlação** | Ligar sinais diferentes sobre o mesmo problema (ex.: do alerta de métrica ao trace e depois ao log da mesma requisição). |
| **Pilares da observabilidade** | Forma tradicional de chamar métricas, logs e traces. |

## 3. Métricas

| Termo | Significado |
|-------|-------------|
| **Série temporal (time series)** | Sequência de valores de uma métrica ordenados no tempo. |
| **Dimensão / label / tag** | Pares chave-valor que detalham uma métrica (ex.: `status="500"`, `rota="/pedidos"`). |
| **Cardinalidade** | Número de combinações únicas de labels de uma métrica. Cardinalidade muito alta (ex.: ID de usuário como label) explode custo e desempenho. |
| **Counter** | Tipo de métrica que só aumenta (ou zera ao reiniciar). Ex.: total de requisições. Costuma ser analisada por taxa. |
| **Gauge** | Valor que sobe e desce. Ex.: memória em uso, conexões ativas. |
| **Histogram** | Distribui observações em faixas (buckets). Permite calcular percentis de latência. |
| **Summary** | Similar ao histogram, mas calcula percentis no próprio cliente. |
| **Percentil (p50, p95, p99)** | Valor abaixo do qual está certa porcentagem das medições. O p99 de 2 s significa que 99% das requisições foram mais rápidas que 2 s. Mostra a cauda de lentidão que a média esconde. |
| **Média vs. percentil** | A média mascara casos lentos. Para latência, percentis costumam ser mais úteis. |
| **Latência** | Tempo que uma requisição leva para ser respondida. |
| **Throughput (vazão)** | Quantidade de trabalho processado por unidade de tempo (ex.: requisições por segundo). |
| **Taxa de erro** | Proporção de requisições que falham sobre o total. |
| **Saturação** | Quanto de um recurso está sendo usado em relação à sua capacidade; indica o quão perto do limite o sistema está. |
| **Utilização** | Percentual do tempo (ou da capacidade) em que um recurso está ocupado. |
| **Granularidade / resolução** | Intervalo entre as amostras (ex.: 1 ponto a cada 15 s). Quanto menor, mais detalhe e mais custo. |
| **Retenção** | Por quanto tempo os dados ficam guardados. |
| **Baseline** | Comportamento normal de uma métrica, usado como referência para detectar desvios. |
| **Anomalia** | Comportamento que foge do padrão esperado. |

## 4. Tracing distribuído

| Termo | Significado |
|-------|-------------|
| **Trace** | Visão completa de uma requisição ao longo de todos os serviços que ela atravessa. |
| **Span** | Unidade de trabalho dentro de um trace (ex.: uma chamada HTTP ou uma query). Tem início, duração e atributos. |
| **Trace ID** | Identificador único que liga todos os spans de uma mesma requisição. |
| **Span ID** | Identificador de um span específico. |
| **Parent span** | Span que originou outro. Forma a hierarquia do trace. |
| **Propagação de contexto** | Repassar o trace ID entre serviços (geralmente via cabeçalhos HTTP) para que o trace continue conectado. |
| **Baggage** | Dados extras de contexto propagados junto com a requisição entre serviços. |
| **Sampling (amostragem)** | Guardar apenas parte dos traces para reduzir custo. |
| **Head-based sampling** | Decide no início da requisição se o trace será guardado. Simples, mas pode perder traces importantes. |
| **Tail-based sampling** | Decide só depois que o trace termina, podendo reter os com erro ou lentos. Mais inteligente, porém mais complexo. |
| **Mapa de serviços (service map)** | Visualização das dependências entre serviços, construída a partir dos traces. |
| **Caminho crítico** | Sequência de spans que determina o tempo total da requisição. |

## 5. Logs

| Termo | Significado |
|-------|-------------|
| **Log estruturado** | Log em formato com campos definidos (normalmente JSON), fácil de filtrar e consultar. |
| **Log não estruturado** | Texto livre, mais difícil de analisar automaticamente. |
| **Nível de log** | Gravidade do registro: DEBUG, INFO, WARN, ERROR, FATAL. |
| **Correlation ID** | Identificador repassado entre serviços para ligar logs da mesma requisição. Pode ser o próprio trace ID. |
| **Agregação de logs** | Reunir logs de várias fontes em um local central para busca. |
| **Parsing** | Extrair campos úteis de um log em texto (ex.: usando regex ou grok). |
| **Índice** | Estrutura que acelera buscas em ferramentas como Elasticsearch. |
| **Ingestão** | Processo de receber e armazenar dados no backend. |
| **Pipeline de logs** | Sequência de etapas que coleta, transforma e envia logs (ex.: Filebeat → Logstash → Elasticsearch). |

## 6. Metodologias

| Termo | Significado |
|-------|-------------|
| **Four Golden Signals** | Quatro sinais do Google SRE para qualquer serviço: **latência, tráfego, erros e saturação**. |
| **Método RED** | Foco em serviços: **Rate** (taxa de requisições), **Errors** (erros) e **Duration** (duração). |
| **Método USE** | Foco em recursos de infraestrutura: **Utilization**, **Saturation** e **Errors**. |
| **Dashboard por camadas** | Organizar painéis do geral (negócio/serviço) para o detalhe (infra), facilitando a investigação. |
| **Drill-down** | Navegar de uma visão geral até o detalhe da causa. |

## 7. Confiabilidade e SRE

| Termo | Significado |
|-------|-------------|
| **SRE (Site Reliability Engineering)** | Disciplina que aplica engenharia de software à operação de sistemas para garantir confiabilidade. |
| **SLI (Service Level Indicator)** | Métrica que mede a qualidade do serviço (ex.: % de requisições respondidas com sucesso em menos de 300 ms). |
| **SLO (Service Level Objective)** | Meta interna para um SLI (ex.: 99,9% de sucesso em 30 dias). |
| **SLA (Service Level Agreement)** | Acordo formal com o cliente, normalmente com consequências contratuais se descumprido. |
| **Error budget** | Margem de falha permitida pelo SLO. Com SLO de 99,9%, o orçamento é 0,1% de indisponibilidade no período. |
| **Burn rate** | Velocidade com que o error budget está sendo consumido. Base de alertas modernos de SLO. |
| **Disponibilidade** | Proporção do tempo em que o serviço está funcionando corretamente. |
| **"Noves" de disponibilidade** | 99% ≈ 3,65 dias de indisponibilidade por ano; 99,9% ≈ 8,76 horas; 99,99% ≈ 52 minutos. |
| **Toil** | Trabalho manual, repetitivo e automatizável que não gera valor duradouro. |
| **Confiabilidade** | Probabilidade de o sistema cumprir sua função sem falhar durante determinado período. |

## 8. Alertas e incidentes

| Termo | Significado |
|-------|-------------|
| **Alerta** | Notificação disparada quando uma condição é atingida. |
| **Threshold (limiar)** | Valor limite que, ao ser ultrapassado, aciona o alerta. |
| **Alerta baseado em sintoma** | Alerta sobre o que o usuário sente (lentidão, erros), em vez de causas internas. Costuma gerar menos ruído. |
| **Alert fatigue (fadiga de alertas)** | Cansaço causado por excesso de alertas, levando a ignorar os que importam. |
| **Falso positivo** | Alerta disparado sem existir problema real. |
| **Falso negativo** | Problema real que não gerou alerta. |
| **Runbook** | Documento com o passo a passo para tratar um alerta ou incidente específico. |
| **On-call (plantão)** | Escala de pessoas responsáveis por responder a incidentes fora do expediente. |
| **Escalonamento** | Acionar níveis superiores de suporte quando o primeiro nível não resolve. |
| **Incidente** | Evento que degrada ou interrompe um serviço. |
| **Severidade** | Classificação do impacto de um incidente (ex.: SEV1 a SEV4). |
| **MTTD** | *Mean Time To Detect*: tempo médio para detectar um problema. |
| **MTTR** | Tempo médio de recuperação. O "R" pode significar *Repair*, *Recovery*, *Respond* ou *Resolve*, então vale deixar claro qual definição está em uso. |
| **MTBF** | *Mean Time Between Failures*: tempo médio entre falhas. |
| **RCA (Root Cause Analysis)** | Análise de causa raiz: investigação para descobrir a origem de um problema. |
| **Postmortem** | Documento escrito após um incidente, descrevendo linha do tempo, causas e ações de melhoria, sem buscar culpados (*blameless*). |
| **Blameless** | Cultura de focar em falhas de processo e sistema, não em pessoas. |

## 9. OpenTelemetry

| Termo | Significado |
|-------|-------------|
| **OpenTelemetry (OTel)** | Padrão aberto e conjunto de ferramentas para gerar, coletar e exportar telemetria, independente de fornecedor. Projeto da CNCF. |
| **API** | Interface que o código usa para criar telemetria. |
| **SDK** | Implementação da API: processa e exporta os dados. |
| **Auto-instrumentação** | Instrumentação automática, sem alterar o código, via agentes ou bibliotecas. |
| **Instrumentação manual** | Criar spans e métricas no código para capturar detalhes de negócio. |
| **OTel Collector** | Serviço que recebe, processa e exporta telemetria para um ou mais backends. |
| **Receiver** | Componente do Collector que recebe dados (ex.: OTLP, Prometheus). |
| **Processor** | Componente que transforma os dados no caminho (filtrar, agrupar em lotes, enriquecer). |
| **Exporter** | Componente que envia os dados para um backend. |
| **Pipeline (Collector)** | Combinação de receivers → processors → exporters para cada tipo de sinal. |
| **OTLP** | *OpenTelemetry Protocol*: protocolo padrão de transmissão de telemetria (gRPC ou HTTP). |
| **Resource attributes** | Atributos que descrevem a origem da telemetria (nome do serviço, versão, ambiente). |
| **Semantic conventions** | Nomes padronizados para atributos, para que dados de ferramentas diferentes sejam compatíveis. |
| **Agent vs. Gateway** | Collector rodando junto da aplicação (agent) ou como ponto central que recebe de vários (gateway). |
| **Vendor-neutral** | Não preso a um fornecedor: troca-se o backend sem reinstrumentar a aplicação. |

## 10. Prometheus e Grafana

| Termo | Significado |
|-------|-------------|
| **Prometheus** | Sistema de monitoramento e banco de séries temporais, muito usado em ambientes cloud-native. |
| **Scrape** | Ato de o Prometheus buscar (puxar) métricas de um alvo em intervalos regulares. |
| **Target** | Endpoint monitorado, de onde o Prometheus coleta métricas. |
| **Modelo pull vs. push** | No *pull* o servidor busca os dados; no *push* a aplicação envia. Prometheus é, por padrão, pull. |
| **Exporter** | Programa que expõe métricas de um sistema que não as entrega nativamente (ex.: Node Exporter para servidores Linux). |
| **PromQL** | Linguagem de consulta do Prometheus. |
| **Alertmanager** | Componente que agrupa, silencia e roteia os alertas do Prometheus (e-mail, Slack etc.). |
| **Recording rule** | Regra que pré-calcula consultas pesadas e guarda o resultado como nova série. |
| **Pushgateway** | Ponte para jobs de curta duração enviarem métricas ao Prometheus. |
| **Grafana** | Plataforma de visualização e dashboards que consulta várias fontes de dados. |
| **Data source** | Conexão do Grafana com um backend (Prometheus, Loki, Elasticsearch etc.). |
| **Dashboard / Panel** | Painel completo e cada gráfico individual dentro dele. |
| **Variável de dashboard** | Filtro dinâmico (ex.: escolher ambiente ou serviço) que altera as consultas. |
| **Loki** | Sistema de logs da família Grafana, indexa apenas labels. |
| **Tempo** | Backend de traces da família Grafana. |
| **Mimir** | Armazenamento escalável de métricas compatível com Prometheus. |

## 11. Zabbix

| Termo | Significado |
|-------|-------------|
| **Zabbix** | Plataforma de monitoramento de infraestrutura (servidores, redes, aplicações). |
| **Host** | Dispositivo ou sistema monitorado. |
| **Item** | Dado individual coletado de um host (ex.: uso de CPU). |
| **Trigger** | Expressão lógica que avalia os itens e define quando há um problema. |
| **Template** | Conjunto reutilizável de itens, triggers e gráficos aplicável a vários hosts. |
| **Zabbix Agent** | Software instalado no host para coletar dados localmente. |
| **Zabbix Proxy** | Coletor intermediário que reúne dados de uma rede ou site e envia ao servidor. |
| **Low-Level Discovery (LLD)** | Descoberta automática de elementos (discos, interfaces) para criar itens sem configuração manual. |
| **SNMP** | Protocolo muito usado para monitorar equipamentos de rede. |
| **Action** | Configuração que define o que fazer quando um problema ocorre (notificar, executar script). |
| **Média / agente ativo vs. passivo** | No modo passivo o servidor pergunta ao agente; no ativo o agente envia os dados por conta própria. |

## 12. Protheus

| Termo | Significado |
|-------|-------------|
| **Protheus** | ERP da TOTVS. |
| **AppServer** | Servidor de aplicação do Protheus, que executa as rotinas e atende as conexões. |
| **DBAccess** | Camada de acesso ao banco de dados usada pelo Protheus. |
| **License Server** | Serviço que controla as licenças de uso do ambiente. |
| **SmartClient** | Cliente usado pelo usuário para acessar o Protheus. |
| **Console log** | Log do AppServer com mensagens de execução e erros. Fonte importante de investigação. |
| **Thread** | Linha de execução atendendo a uma conexão ou rotina. Número e estado das threads indicam carga e travamentos. |

## 13. Tipos de monitoramento

| Termo | Significado |
|-------|-------------|
| **APM (Application Performance Monitoring)** | Monitoramento do desempenho de aplicações: tempo de resposta, erros e dependências. |
| **RUM (Real User Monitoring)** | Coleta de dados de experiência de usuários reais no navegador ou app. |
| **Synthetic monitoring** | Simulação de acessos automatizados para testar disponibilidade e desempenho de forma proativa. |
| **Blackbox monitoring** | Observa o sistema de fora, como o usuário (ex.: a página abre?). |
| **Whitebox monitoring** | Observa dados internos do sistema (métricas, logs, traces). |
| **Health check** | Verificação simples que indica se um serviço está saudável. |
| **Heartbeat** | Sinal periódico enviado para provar que algo está vivo. A ausência dele gera alerta. |
| **Uptime** | Tempo em que um serviço ou servidor está no ar. |
| **Infraestrutura como código (IaC)** | Definir e versionar infraestrutura e configurações de monitoramento em código. |
| **Observability as code** | Versionar dashboards, alertas e regras de monitoramento como código. |

---

## ✍️ Como evoluir este arquivo

- Ao estudar um termo novo, adicione-o na seção certa.
- Sempre que possível, inclua um **exemplo prático** do lab onde ele apareceu.
- Se um termo tiver mais de um significado entre ferramentas, anote a diferença.
