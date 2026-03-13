# Pokemon Data Ingestion Pipeline

This repository contains a data engineering pipeline built with **[dlt (Data Load Tool)](https://dlthub.com/)** to extract information from a Pokémon API and load it into a **ClickHouse** analytical database.

## What does this project do?

The project automates the ingestion of data from a web API into an analytical destination by performing the following steps:

1. **Extract:** Connects to API endpoints to fetch lists of Pokémon and their respective berries. This logic lives in the `pokemon/__init__.py` module.
2. **Normalize and Load:** Through `dlt`, the JSON response from the API is efficiently normalized and loaded into a **ClickHouse** database. The data is structured into tables under the dataset/schema named `pokemon_data`.

## Main Files

- `pokemon_pipeline.py`: The main script or entry point. Running this file instantiates the pipeline to ClickHouse and commands it to extract/load the selected resources (`pokemon` and `berries`).
- `pokemon/__init__.py`: Defines the data "source". Here are the functions that make HTTP calls (via `requests`) and use `@dlt.resource` decorators to expose the data to the pipeline.
- `.dlt/secrets.toml` and `.env`: These are used to handle secure configurations like credentials, hosts, and connection ports for ClickHouse (injected into dlt via environment variables).
- `pyproject.toml` / `uv.lock`: Defines the Python project dependencies, the most important being `dlt` and the necessary drivers/clients (`clickhouse-connect`, `clickhouse-driver`).

## How to run it

1. Make sure you have the dependencies installed in your virtual environment (e.g., using `uv` or `pip`).
2. Configure your ClickHouse server connection parameters using environment variables in the `.env` file.
3. Run the pipeline:

```bash
python pokemon_pipeline.py
```
Upon completion, if everything is configured correctly, you will see a confirmation in the console that the `pokemon` and `berries` tables have been loaded into your database.
