# The Molecular Phylogeny Tool
[Open Google Colab Notebook](https://colab.research.google.com/drive/1lmqZzFO-u8AxBCfVA4icfelTMmxDdwPU?usp=sharing)
A bioinformatics script to estimate evolutionary relationships between species. It analyzes sequence similarity across distinct animal groups.

## Features
- Transcribes DNA sequences cleanly.
- Standardizes mixed-case animal data.
- Automatically calculates genetic similarity.
- Outputs aligned position metrics.

## How It Works
1. Accepts three distinct inputs.
2. Formats strings into uppercase.
3. Loops through aligned positions.
4. Counts exact nucleotide matches.

## Sample Execution Data
- **Sample 1**: `ATGC`
- **Sample 2**: `CGTA`
- **Sample 3**: `CGAT`
- **Calculated Results Matrix**:
  - Sample 1 vs Sample 2: 0.0%
  - Sample 2 vs Sample 3: 50.0%
  - Sample 3 vs Sample 1: 0.0%
