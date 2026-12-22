# Rota de Marcos · ARA 3801

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="Rota de Marcos logo">

**Planejador de adaptações de leitura de tela com etapas, custos estimados e prioridades.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Planejador de adaptações de leitura de tela com etapas, custos estimados e prioridades. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Ordene as adaptações para cada etapa destravar a próxima para quem é afetado.
- Custos aqui são suas estimativas: peça orçamentos reais antes de comprometer verba.
- Etapas prioritárias removem bloqueios completos, não são as mais fáceis.
- Reveja o plano com quem usa a adaptação, não só sobre essas pessoas.

![Print da interface](assets/print.png)

## Como rodar

Você precisa do [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:38010> — EN by default, PT/ES in the selector (preference saved).

## Exemplo real (demo determinística)

Entradas (see `exemplo/entrada.json`):

- **Etapas de adaptação planejadas** = `20.0`
- **Semanas disponíveis** = `4.0`
- **Custo estimado por etapa** = `50.0`
- **Etapas prioritárias primeiro** = `5.0`

Saídas:

- **Custo total estimado**: `1000.0`
- **Etapas por semana**: `5.0`
- **Parcela prioritária (%)**: `25.0`
- **Dias do plano**: `28.0`

```console
$ ./bin/ara3801 demo
Landmark Route
{"agent": "ara3801", "name": "Landmark Route", "inputs": [20.0, 4.0, 50.0, 5.0], "result": [1000.0, 5.0, 25.0, 28.0]}
$ ./bin/ara3801 calculate 20.0 4.0 50.0 5.0 3
```

![Figura principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3801","port":38010}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e no `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus números nunca saem desta máquina.

## Limites honestos

Auxílio de planejamento e prática, não auditoria profissional de acessibilidade nem aconselhamento de saúde: cada número é digitado por você, a demo é determinística offline e nenhuma tecnologia assistiva, leitor de tela, legendagem ou serviço de Libras roda dentro deste agente. Acessibilidade real se verifica com pessoas com deficiência usando a própria tecnologia; deveres legais (por exemplo alegações de conformidade WCAG ou a lei local de acessibilidade) pedem profissionais qualificados e fontes oficiais.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo, variante, validação, página trilíngue, exemplo de acessibilidade - skip link, foco visível, aria-live, movimento reduzido, textos alternativos - READMEs linkados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Part of the ARA family (38xx · Accessibility, Inclusion & Independent Living).
