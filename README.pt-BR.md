# Planejador de Segurança no Trânsito e do Pedestre · ARA 5665

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5665/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5665/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Planejador de Segurança no Trânsito e do Pedestre logo">

**Planejador local de segurança no trânsito e do pedestre com metas, tarefas, prazos e lembretes no aparelho.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Planejador local de segurança no trânsito e do pedestre com metas, tarefas, prazos e lembretes no aparelho. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Prazo vira número semanal: checagens de segurança restantes divididas pelas semanas do plano. Ajuste o ritmo, nunca pule a checagem que protege alguém.
- Segurança no trânsito é hábito de olhar: pare, olhe para os dois lados duas vezes, atravesse onde o motorista espera você e guarde o celular até o outro lado.
- Progresso é informação, não pressão: uma semana de segurança mais lenta é dado para o plano, e ensaiar com calma vem antes da pressa para o prazo. Em emergência, ligue primeiro para o número local de emergência.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; nada sobre sua casa, rotinas, saúde ou você é enviado a lugar nenhum.

![Screenshot](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:56650> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Rotinas de segurança no trânsito planejadas** = `26.0`
- **Já feito** = `6.5`
- **Feito por semana** = `1.0`
- **Semanas do plano** = `9.0`

Saídas:

- **Falta fazer**: `19.5`
- **Necessário por semana**: `2.17`
- **Projeção no prazo**: `15.5`
- **Progresso até aqui (%)**: `25.0`

```console
$ ./bin/ara5665 demo
Road & Pedestrian Safety Planner
{"agent": "ara5665", "name": "Road & Pedestrian Safety Planner", "inputs": [26.0, 6.5, 1.0, 9.0], "result": [19.5, 2.17, 15.5, 25.0]}
$ ./bin/ara5665 calculate 26.0 6.5 1.0 9.0 1
```

![Número principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interface web trilíngue |
| `GET /api/health` | `{"ok":true,"agent":"ara5665","port":56650}` |
| `GET /api/demo` | Demo determinística em JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e em `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Sua casa, rotinas e notas nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: sem contas, sem rastreamento, nada sai deste aparelho. Ensina só prevenção e preparo e não substitui serviços de emergência nem profissionais qualificados. Em emergência, ligue primeiro para o número local de emergência. Segurança no trânsito é hábito de olhar: pare, olhe para os dois lados duas vezes, atravesse onde o motorista espera você e guarde o celular até o outro lado.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de ritmo, validação, limites educativos nos três idiomas, export/import local, página trilíngue, exemplo de acessibilidade - link de pular, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs ligados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Parte da família ARA (56xx · Segurança & Primeiros Socorros, educativo).
