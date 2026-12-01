# Spatial SQL Analysis with PostgreSQL & PostGIS

**Student:** Irene Dickinson
**Course:** GIST 604B – Open Source GIS
**Module:** 4– PostGIS Database Orchestration
**University of Arizona**

## Project Description
This project uses PostgreSQL and its spatial extension, PostGIS, to store, query, and analyze spatial data with SQL. Working in a containerized development environment, I completed a series of exercises that start with basic SQL and build up to geometry operations, spatial relationships, and spatial joins. The database runs in a separate PostGIS container managed by Docker, and the data is downloaded and prepared inside the Codespace.

## Tools and Technologies
- **PostgreSQL**: relational database
- **PostGIS**: spatial extension for PostgreSQL
- **SQL**: query language
- **Docker / Docker Compose**: runs the PostGIS database container
- **Dev Containers / GitHub Codespaces**: a reproducible development environment
- **VS Code PostgreSQL extension**: writing and running queries

## What I Did
- Wrote basic SQL queries to select, filter, sort, and aggregate attribute data
- Worked with geometry data using PostGIS functions [e.g. `ST_Area`, `ST_Length`, `ST_Centroid`, `ST_Transform`]
- Analyzed spatial relationships between features [e.g. `ST_Intersects`, `ST_Contains`, `ST_Within`, `ST_DWithin`]
- Performed spatial joins to combine attributes from different layers based on location
- Ran queries against a PostGIS database in a Docker container from inside VS Code

## How to View / Run

**Option 1: GitHub Codespaces (recommended)**
1. Click the green **Code** button → **Codespaces** → **Create codespace on main**.
2. The dev container builds the environment, starts the PostGIS database with Docker Compose, and downloads and prepares the data.
3. Open any file in `sql/` and run the queries with the VS Code PostgreSQL extension.

**Option 2: Browse the code**
Open the files in `sql/` on GitHub to read the exercises and my queries. Data is not stored in this repository.

## Repository Structure
```
.
├── .devcontainer/
│   ├── devcontainer.json             # Codespace configuration
│   └── Dockerfile                    # Development container image
├── demos/                            # SQL scripts discussed in lectures
│   ├── demo_aggregation_queries.sql
│   ├── demo_basic_queries.sql
│   ├── demo_filtering_queries.sql
│   └── demos_postgis_queries.sql
├── sql/                              # Exercises with my completed queries
│   ├── 01_basic_sql_queries.sql
│   ├── 02_geometry_queries.sql
│   ├── 03_spatial_relationships.sql
│   └── 04_spatial_joins.sql
├── .gitignore
├── docker-compose.yml                # PostGIS database container
└── README.md
```
