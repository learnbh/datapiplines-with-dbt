# Data Pipelines with dbt

In this repository you will find an introduction to dbt.

- [01 - Intro to dbt](./01-dbt-intro.md): Build and test a Postgres-based dbt project.
- [02 - Dockerize dbt](./02-dockerize-dbt.md): Run the same project in Docker against Postgres.
- [03 - DuckDB](./03-optional-duckdb.md): Run the same project with DuckDB (optional).

## Learning Path

The main walkthrough in [01-dbt-intro](./01-dbt-intro.md) is self-contained. It shows you how to:

1. Create a Python 3.11 environment
2. Start a local Postgres container
3. Load the January 2025 Yellow Taxi source data into `public.yellow_taxi`
4. Build, test and document a dbt project on top of that source

Treat chapter 01 as the source of truth for first-time setup. Chapters 02 and 03 both assume you already finished that workspace, with chapter 03 being optional.

## Solutions

Chapter-end snapshots are available in [solutions](./solutions/README.md):

- [solutions/01-dbt-intro](./solutions/01-dbt-intro): chapter 01 end state
- [solutions/02-dockerize-dbt](./solutions/02-dockerize-dbt): chapter 02 end state
- [solutions/03-optional-duckdb](./solutions/03-optional-duckdb): chapter 03 optional end state

Use these as reference states if you want to compare your work with a validated version of the project. They complement the tutorials, but they are not meant to replace the step-by-step walkthroughs.

## Setup

- Please make sure you **use this repository as a template**.

- There will be no virtual environment created at this stage.

- You will need **Docker Desktop** installed and running on your machine. If you do not have it installed, please follow the [installation instructions](https://docs.docker.com/get-docker/).

## Learning Objectives

By the end of this repository, you should be able to:

- Build a beginner-friendly dbt project on top of Postgres.
- Run the same dbt project inside Docker.
- Switch the same project to DuckDB with only small configuration changes.
- Understand how staging, intermediate and mart layers fit together in a simple analytics pipeline.
