# Planejador de Limpeza e Coleta · ARA 6051

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara6051/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6051/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Planejador de Limpeza e Coleta logo">

**Calendário de coleta de lixo e reciclagem do bairro.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Calendário de coleta de lixo e reciclagem do bairro. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Coloque o lixo na véspera só onde a sua rua permite e recolha o recipiente depois da coleta, para a calçada ficar livre para todos.
- Separe os recicláveis secos e limpos: uma enxaguada rápida evita o saco recusado, e o vidro vai embrulhado para proteger quem coleta.
- Progresso é informação, não pressão: uma semana de cidade mais lenta é dado para o plano, e a vida real dita o ritmo antes de qualquer prazo. Para decisões de saúde ou emergência, procure profissional habilitado ou serviços de emergência.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; nada sobre seus vizinhos, sua casa ou você é enviado a lugar nenhum.

![Captura de tela](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:60510> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Dias de coleta a agendar no mês** = `24.0`
- **Já agendados** = `6.0`
- **Coletas por semana** = `3.0`
- **Semanas do plano** = `6.0`

Saídas:

- **Dias que faltam agendar**: `18.0`
- **Necessário por semana**: `3.0`
- **Projeção de dias agendados**: `24.0`
- **Progresso do plano (%)**: `25.0`

```console
$ ./bin/ara6051 demo
Cleaning & Collection Planner
{"agent": "ara6051", "name": "Cleaning & Collection Planner", "inputs": [24.0, 6.0, 3.0, 6.0], "result": [18.0, 3.0, 24.0, 25.0]}
$ ./bin/ara6051 calculate 24.0 6.0 3.0 6.0 1
```

![Figura principal por ritmo](assets/grafico.svg)

## API

| Rota | Descrição |
|---|---|
| `GET /` | Interface web trilíngue |
| `GET /api/health` | `{"ok":true,"agent":"ara6051","port":60510}` |
| `GET /api/demo` | Demo determinística em JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e no `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus vizinhos, sua casa e suas notas nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: sem contas, sem rastreamento, nada sai deste aparelho e nenhum dado de vizinhos ou da sua casa é enviado a lugar nenhum. Não substitui profissional habilitado nem serviços de emergência e não dá recomendação personalizada de saúde ou segurança. Saúde e emergência são só educativos: em emergência, ligue para os serviços de emergência. Dias de coleta, ecopontos e manejo de árvores seguem os serviços da sua cidade: confira os horários oficiais antes de agir. Coloque o lixo na véspera só onde a sua rua permite e recolha o recipiente depois da coleta, para a calçada ficar livre para todos.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de ritmo, validação, limites educativos nos três idiomas, exportar/importar local, página trilíngue, exemplo de acessibilidade - link de pulo, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs linkados, gráfico determinístico), a demo, um diff do gráfico e um build limpo.

## License

MIT © 2026 allyxzs. Parte da família ARA (60xx · Bairro, Cidade & Vida Urbana).
