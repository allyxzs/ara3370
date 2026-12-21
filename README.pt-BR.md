# Medidas e unidades · Explorador · ARA 3370

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Explora conversões de unidade termo a termo: termo n, soma acumulada, média e o próximo termo.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Explora conversões de unidade termo a termo: termo n, soma acumulada, média e o próximo termo. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Escreva os três primeiros termos à mão antes de confiar na fórmula.
- A média de uma sequência aritmética é o termo do meio — confira.
- Passo negativo transforma crescimento em contagem regressiva; teste.
- Escalar cada termo escala a soma pelo mesmo fator.

![Print da interface](assets/print.png)

## Como rodar

Você precisa do [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:33700> — EN by default, PT/ES in the selector (preference saved).

## Exemplo real (demo determinística)

Entradas (see `exemplo/entrada.json`):

- **Primeiro termo** = `2.5`
- **Passo entre termos** = `100.0`
- **Quantos termos** = `10.0`
- **Fator de escala** = `1.0`

Saídas:

- **Último termo**: `902.5`
- **Soma dos termos**: `4525.0`
- **Termo médio**: `452.5`
- **Próximo termo**: `1002.5`

```console
$ ./bin/ara3370 demo
Measurement & Units Explorer
{"agent": "ara3370", "name": "Measurement & Units Explorer", "inputs": [2.5, 100.0, 10.0, 1.0], "result": [902.5, 4525.0, 452.5, 1002.5]}
$ ./bin/ara3370 calculate 2.5 100.0 10.0 1.0 3
```

![Figura principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3370","port":33700}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e no `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus números nunca saem desta máquina.

## Limites honestos

É um auxílio lúdico de aprendizagem: as fórmulas são exatas para o modelo mostrado (passos aritméticos, ajuste quadrático de padrão, geometria de quadrado/círculo), mas padrões reais podem quebrar o modelo. Probabilidade aqui é para dados, moedas e brincadeira em sala — nunca dica de aposta. Confira resultados surpreendentes à mão; é aí que mora o aprendizado.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo, variante, validação, página trilíngue, READMEs linkados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Part of the ARA family (33xx · Living Math & Patterns).
