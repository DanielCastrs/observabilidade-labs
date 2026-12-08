# 🔭 Observabilidade Labs

> Um repositório vivo para juntar conhecimento sobre observabilidade e evoluir um pouco mais a cada dia.

Aqui eu reúno laboratórios práticos, anotações teóricas e experimentos com as principais ferramentas de observabilidade e monitoramento. A ideia é simples: **aprender fazendo, registrar o que aprendi e compartilhar o caminho**, incluindo os erros e os problemas que apareceram pelo caminho.

---

## 🎯 Objetivo

- Construir base **teórica** sólida (conceitos, padrões e boas práticas de observabilidade e SRE)
- Ganhar experiência **prática** subindo, configurando e quebrando ambientes reais de laboratório
- Documentar cada aprendizado de forma clara e reproduzível
- Evoluir continuamente: pequenos avanços, todos os dias

---

## 🗺️ Mapa dos laboratórios

| Pasta | Tema | Status |
|-------|------|--------|
| [`00-fundamentos`](./00-fundamentos) | Pilares (métricas, logs, traces), Golden Signals, RED/USE, SLI/SLO | 🔜 Planejado |
| [`grafana-prometheus`](./grafana-prometheus) | Métricas, PromQL, dashboards e alertas | 🔜 Planejado |
| [`otel`](./otel) | OpenTelemetry: instrumentação, Collector e traces | 🔜 Planejado |
| [`elk`](./elk) | Elasticsearch + Kibana: logs e investigação | 🔜 Planejado |
| [`zabbix`](./zabbix) | Monitoramento tradicional de infraestrutura | 🔜 Planejado |
| [`protheus`](./protheus) | Monitoramento de ambiente Protheus (ERP TOTVS) | 🔜 Planejado |
| [`cenarios-integrados`](./cenarios-integrados) | Stack completa, simulação de incidentes e postmortems | 🔜 Planejado |

**Legenda:** 🔜 Planejado · 🚧 Em andamento · ✅ Concluído

---

## 📁 Estrutura do repositório

```
observabilidade-labs/
├── README.md
├── docs/                    # Teoria, glossário e decisões
├── 00-fundamentos/
├── grafana-prometheus/
├── otel/
├── elk/
├── zabbix/
├── protheus/
└── cenarios-integrados/
```

Cada laboratório segue o mesmo padrão:

```
<ferramenta>/
├── README.md                # Objetivo, arquitetura, passo a passo e aprendizados
├── docker-compose.yml       # Ambiente reproduzível com um comando
├── configs/                 # Arquivos de configuração
├── dashboards/              # Dashboards exportados
├── prints/                  # Evidências e capturas de tela
└── TROUBLESHOOTING.md       # Problemas encontrados e como resolvi
```

---

## 🚀 Como usar

```bash
# Clone o repositório
git clone https://github.com/DanielCastrs/observabilidade-labs.git
cd observabilidade-labs

# Entre no laboratório desejado
cd grafana-prometheus

# Suba o ambiente
docker compose up -d
```

Cada pasta tem seu próprio README com os pré-requisitos e o passo a passo.

---

## 🧭 Princípios

1. **Reprodutível**: qualquer pessoa deve conseguir subir o lab com poucos comandos.
2. **Documentado**: se não está escrito, não foi aprendido de verdade.
3. **Prático antes de perfeito**: começar simples e melhorar em ciclos.
4. **Honesto**: registrar erros, dúvidas e o que ainda não entendi.
5. **Contínuo**: constância vale mais do que intensidade.

---

## 📚 Referências de estudo

- [Google SRE Book](https://sre.google/sre-book/table-of-contents/)
- [OpenTelemetry Docs](https://opentelemetry.io/docs/)
- [Prometheus Docs](https://prometheus.io/docs/)
- [Grafana Docs](https://grafana.com/docs/)
- [Zabbix Documentation](https://www.zabbix.com/documentation/current/)
- *Observability Engineering* — Charity Majors, Liz Fong-Jones e George Miranda

---

## ⚠️ Aviso

Todos os cenários, dados, nomes e configurações deste repositório são **fictícios ou criados exclusivamente para estudo**. Nenhuma informação de empregadores ou ambientes de produção é publicada aqui.

---

## 📈 Evolução

Este repositório está em construção constante. Acompanhe os commits para ver o progresso, e fique à vontade para abrir uma *issue* com sugestões ou correções.

---

## 👤 Autor

**Daniel Castro** — [@DanielCastrs](https://github.com/DanielCastrs)

*Aprendendo, testando, quebrando e documentando. Um dia de cada vez.* 🌱
