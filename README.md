# Prolysis

Prolysis is a web application for process mining. It discovers process models from event logs. In addition, it uses information that most discovery tools ignore: which cases are desirable, which cases are undesirable, and what domain experts know about the process.

![The home page of Prolysis with its three groups of tools](images/home.png)

## What you can do with Prolysis

An analysis has three steps. All pages share one workspace, so the result of one page can be the input of another page.

1. **Prepare the inputs.** Split an event log `L` into desirable cases `L+` and undesirable cases `L-`, or extract a set of rules `R` from a text.
2. **Discover a model.** Use `L+` and `L-`, or an event log together with rules.
3. **Evaluate the model.** Compare several models on the same two event logs.

| Page | What it does | Input | Output |
|---|---|---|---|
| **Log comparison** | Compares two event logs visually | `L+`, `L-` | Statistics, trace variants, directly-follows graphs |
| **X-PVI** | Finds ranges of an indicator, such as the case duration, with different behavior, and explains the differences | `L`, indicator | Segments of `L`, which you label as `L+` or `L-` |
| **Rule editor** | Lets you compose rules manually | Activities of `L` | `R` |
| **LLM rule extraction** | Translates a process description into rules with a large language model | Text, activities of `L` | `R` |
| **Discriminative rules** | Learns rules that separate `L+` from `L-` | `L+`, `L-` | Rules and groups of cases |
| **IMbi** | Discovers a model that supports `L+` and avoids `L-` | `L+`, `L-` | Model (BPMN) and its metrics |
| **IMr** | Discovers a model that follows rules | `L`, `R` | Model (BPMN) and its metrics |
| **IMf** | Discovers a model from one event log, as a baseline | `L` | Model (BPMN) and its metrics |
| **Compare models** | Evaluates models on the same two event logs | Models, `L+`, `L-` | Metrics and models next to each other |

![The comparison of two models on the same event logs](images/compare.png)

## Run it

You need [Docker](https://docs.docker.com/get-docker/) with Docker Compose.

```bash
git clone https://github.com/aliNorouzifar/prolysis-web.git
cd prolysis-web
cp .env.example .env
docker compose up --build
```

Then open <http://localhost:8080> and click **Load sample data** on the home page. The sample data consists of small synthetic event logs in the roles of `L`, `L+`, and `L-`. You can try the log-based pages with them before you upload your own event logs as XES or CSV files.

The application uses the ports 8080, 8000, and 443. If port 8080 is already in use, change `HTTP_PORT` in the file `.env`. To stop the application, press Ctrl+C or run `docker compose down`.

The page **LLM rule extraction** needs an API key of a provider (OpenAI, Google, or DeepSeek). You enter the key on the page. It is used for your requests, and it is not stored or logged. All other pages work without a key.

## Web application and Python package

| Software | Purpose |
|---|---|
| **`prolysis-web`** (this repository) | The web application. It provides the user interface and stores event logs, rules, and models. |
| [**`prolysis`**](https://pypi.org/project/prolysis/) | The Python package with the algorithms. The web application uses it, and you can also use it in your own programs: `pip install prolysis`. |

Prolysis replaces five prototypes, which belong to single publications. The prototypes remain available to document the published experiments:

| Prototype | Method | Publications |
|---|---|---|
| [X-PVI](https://github.com/aliNorouzifar/X-PVI) | Variant identification | [BPMDS 2024](https://doi.org/10.1007/978-3-031-61007-3_11), [SoSyM 2026](https://doi.org/10.1007/s10270-025-01321-1) |
| [InductiveMiner_bi](https://github.com/aliNorouzifar/InductiveMiner_bi) | IMbi | [SAC 2023](https://doi.org/10.1145/3555776.3577818) |
| [rule_guided_process_discovery](https://github.com/aliNorouzifar/rule_guided_process_discovery) | IMr | [RCIS 2024](https://doi.org/10.1007/978-3-031-59465-6_14), [DKE 2026](https://doi.org/10.1016/j.datak.2025.102508) |
| [domain-guided-process-discovery](https://github.com/aliNorouzifar/domain-guided-process-discovery) | Rules from text, interactive discovery | [BPM Workshops 2024](https://doi.org/10.1007/978-3-031-78666-2_4) |
| [discriminative_process_discovery](https://github.com/aliNorouzifar/discriminative_process_discovery) | Discriminative rules and models | [CoopIS 2025](https://doi.org/10.1007/978-3-032-15538-2_2) |

## Background

The methods are described in the PhD thesis of Ali Norouzifar at RWTH Aachen University. Chapter 8 of the thesis presents this application. The thesis will be linked here after its publication.

## License

[CC BY-NC 4.0](LICENSE). The software is free for non-commercial use. Commercial use requires a separate license.
