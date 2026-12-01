# Network Analysis of the CA-HepPh Collaboration Network

## Project Overview

This project focuses on the structural analysis of a real-world scientific collaboration network using graph theory and network analysis techniques. The dataset represents collaborations between researchers in the high-energy physics phenomenology community.

The main objective is to understand the network structure, identify influential nodes, analyze connectivity, and discover communities using different community detection algorithms.

## Objectives

- Analyze the basic structural properties of the network.
- Study degree distribution and node connectivity.
- Identify important nodes using centrality measures.
- Analyze clustering coefficients and connected components.
- Detect communities using Louvain and Label Propagation algorithms.
- Compare community structures using modularity.
- Generate network visualizations and export analysis results.

## Dataset

**Dataset:** CA-HepPh — High-Energy Physics Phenomenology Collaboration Network  
**Source:** Stanford Network Analysis Project (SNAP)

The dataset represents a scientific collaboration network in which researchers are modeled as nodes and co-authorship relationships are modeled as edges.

Dataset source: https://snap.stanford.edu/data/ca-HepTh.html

> Note: Verify that the downloaded file matches the CA-HepPh dataset used in the notebook. The linked SNAP page is for CA-HepTh, a different dataset.

## Technologies Used

- Python
- NetworkX
- Pandas
- NumPy
- Matplotlib
- Community detection algorithms
- Jupyter Notebook

## Analysis Performed

### 1. Basic Network Properties
- Number of nodes and edges
- Network density
- Average degree
- Connected components
- Degree distribution

### 2. Centrality Analysis
- Degree centrality
- Closeness centrality
- Approximate betweenness centrality

These measures help identify highly connected and structurally important researchers.

### 3. Clustering Analysis

The clustering coefficient is used to measure how frequently a researcher's collaborators are also connected to one another. The analysis examines local and global clustering characteristics.

### 4. Community Detection

Two community detection methods are studied:

- **Louvain algorithm:** Identifies communities by optimizing modularity.
- **Label Propagation algorithm:** Detects communities by iteratively updating node labels based on neighboring nodes.

The detected communities are compared using modularity and community statistics.

### 5. Network Visualization

The project generates visual representations of the network, including degree-based analysis, community structures, and important nodes.

### 6. Data Export

Analysis results and visualizations can be exported into CSV, PNG, and GEXF formats for further analysis and exploration in tools such as Gephi.

## Project Structure

```text
Network-Analysis/
├── NS1_analysis_nag0041_fixed.ipynb
├── dataset/
├── outputs/
│   ├── CSV results
│   ├── PNG visualizations
│   └── GEXF network files
├── NS1 analysis nag0041.pdf
└── README.md
```

*Adjust the filenames and folders to match the files actually present in your repository.*

## Installation

Clone the repository:

```bash
git clone <your-repository-url>
cd Network-Analysis
```

Install the required Python packages:

```bash
pip install networkx pandas numpy matplotlib jupyter
```

If the notebook uses additional packages, install those dependencies as well.

## How to Run

1. Open a terminal in the project directory.
2. Install the required dependencies.
3. Launch Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

4. Open `NS1_analysis_nag0041_fixed.ipynb`.
5. Ensure the correct dataset path is configured.
6. Run the notebook cells sequentially to reproduce the analysis and generate outputs.

## Expected Outcomes

- Quantitative summary of the network's structural properties.
- Identification of influential nodes.
- Analysis of clustering and connectivity.
- Comparison of Louvain and Label Propagation community detection.
- Network visualizations and exported datasets for further investigation.

Actual numerical results should be taken from the successfully executed notebook.

## Conclusion

This project demonstrates how graph theory and network analysis techniques can be applied to real-world collaboration networks. By examining centrality, clustering, connectivity, and community structure, the analysis provides insights into how researchers are connected and how collaboration groups form within a scientific community.

## Author

**Santhosh Nagaraj**  
MSc Computer Science  
VSB – Technical University of Ostrava, Czech Republic
