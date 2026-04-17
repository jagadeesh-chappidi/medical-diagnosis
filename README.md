# Project 4.2: Medical Diagnosis Using Semantic Networks

This project implements a preliminary diagnostic support system using:

- `Semantic Networks` powered by `NetworkX`
- `Frames and slot-filler structures` for structured medical knowledge
- An optional `Neo4j` export/persistence workflow

The system models diseases, symptoms, risk factors, and tests as an interpretable graph and produces explainable candidate diagnoses for a patient profile.

## Features

- Graph-based medical knowledge base with diseases, symptoms, body systems, risk factors, and tests
- Frame objects for diseases, symptoms, and patient instances
- Explainable scoring engine for preliminary differential diagnosis
- Red-flag detection for urgent symptom patterns
- Cypher export and optional Neo4j sync support
- Command-line demo for quick experimentation

## Project Structure

```text
.
|-- main.py
|-- pyproject.toml
|-- requirements.txt
|-- src/
|   `-- medical_diagnosis/
|       |-- __init__.py
|       |-- cli.py
|       |-- diagnosis.py
|       |-- knowledge_base.py
|       |-- models.py
|       `-- neo4j_export.py
`-- tests/
    `-- test_diagnosis.py
```

## Setup

```bash
python -m pip install -r requirements.txt
```

## Run the Demo

```bash
python main.py --demo
```

## Launch the Interface

```bash
python main.py --gui
```

Or diagnose a custom patient:

```bash
python main.py --symptoms fever cough fatigue "loss of taste or smell" --risk-factors "recent viral exposure" --age 42
```

## Neo4j Export

Generate a Cypher file:

```bash
python main.py --export-cypher medical_knowledge_graph.cypher
```

Push directly into Neo4j:

```bash
python main.py --symptoms fever cough fatigue --neo4j-uri bolt://localhost:7687 --neo4j-user neo4j --neo4j-password password
```

## Example Output

The diagnostic engine returns:

- Ranked candidate diagnoses
- Confidence score
- Matched symptoms
- Matched risk factors
- Missing high-signal symptoms
- Suggested confirmatory tests
- Red-flag warnings

## Important Note

This is an educational decision-support prototype for preliminary reasoning only. It is **not** a substitute for professional medical diagnosis, emergency care, or treatment decisions.
