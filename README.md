# Food-Derived Benzofuran Scaffolds as Multi-Target Anticancer Agents

Network pharmacology, ADMET screening and molecular docking of 200 food-derived phytochemicals (FDPs) containing a benzofuran scaffold, to identify possible multi-target anticancer lead compounds.

**Published paper:** Barua S, Prathiksha H, Dsouza AN, Balaji S. *Food-derived benzofuran scaffolds as multi-target anticancer agents through network pharmacology, ADMET, and molecular docking.* International Journal of Food Science and Technology, 2026, 61(1), vvag119. https://doi.org/10.1093/ijfood/vvag119

> All results are computational predictions and have not been validated experimentally.

## Overview

Benzofuran is a privileged scaffold in anticancer drug design, but few studies have looked at benzofuran scaffolds from food-derived phytochemicals across multiple cancer targets. This study screens such compounds with ADMET filters and a network-based approach, then checks the top candidates by docking against cancer-associated proteins.

## Workflow

1. **Compound retrieval:** 200 benzofuran-containing FDPs collected from FooDB, PubChem, PhytoHub, LOTUS and IMPPAT, using defined inclusion criteria (benzofuran core, documented dietary source, well-defined structure).
2. **Target identification:** cancer-associated human targets from the Comparative Toxicogenomics Database and ChEMBL, plus predicted targets from SwissTargetPrediction.
3. **Network construction:** a compound-target network built in Cytoscape (v3.10.2) from the 200 FDPs (1,527 nodes, 16,172 edges).
4. **ADMET filtering (ADMETlab 3.0):** molecular weight below 500 Da gave 144 compounds, plasma protein binding of 90% or less gave 49, and structural screening gave a final set of 30 FDPs.
5. **Annotated network and topology:** a network of 543 nodes and 1,404 edges for the 30 FDPs, analysed with CytoHubba (degree, MCC, MNC, bottleneck, closeness, betweenness and other measures) and CyPlot.
6. **Toxicity screening (ADMETlab 3.0):** thresholds below 0.7 for cardiotoxicity, mutagenicity, hepatotoxicity, neurotoxicity and nephrotoxicity left 12 compounds.
7. **Molecular docking:** hub compounds docked against five cancer-associated proteins with PyRx (AutoDock Vina), compared with co-crystallised reference ligands.

## Docking targets

| PDB ID | Target |
|---|---|
| 6D1Y | Tyrosine-protein kinase receptor |
| 6DW3 | SAMHD1 |
| 5BVD | MAPK1 / ERK2 |
| 2VEU | Protein tyrosine phosphatase 1B (PTP1B) |
| 3S79 | Human placental aromatase |

## Key results

- Psoralen had the highest degree in the annotated network (98), followed by isopimpinellin and 4-hydroxyphthalide.
- Egonol glucoside bound MAPK1/ERK2 (5BVD) with −9.0 kcal/mol.
- Methylpicraquassioside A bound SAMHD1 (6DW3) with −9.9 kcal/mol.
- Byakangelicin and gravolenic acid showed binding affinities of about −8.5 and −8.0 kcal/mol with the tyrosine-protein kinase receptor.
- Persistent interactions across several targets suggest multi-target potential for benzofuran-containing FDPs.

See the paper for the full docking table and interaction figures.

## My contribution

Second author. The paper's author contributions credit me with data curation, methodology, software, visualisation and writing of the original draft, ADMET analysis, molecular docking in PyRx and visualisation of protein-ligand interaction.

## Tools

| Step | Tool |
|---|---|
| Compound sources | FooDB, PubChem, PhytoHub, LOTUS, IMPPAT |
| Target sources | CTD, ChEMBL, SwissTargetPrediction |
| Network analysis | Cytoscape 3.10.2, CytoHubba, CyPlot |
| ADMET and toxicity | ADMETlab 3.0 |
| Protein preparation | Swiss-PDB Viewer 4.10, AutoDockTools 1.5.7 |
| Ligand preparation | PubChem structures, Open Babel |
| Docking | PyRx (AutoDock Vina) |

## Repository structure

```
.
├── README.md
├── data/
│   ├── adme_filtered_30.csv        # the 30 FDPs after ADMET and structural screening
│   └── toxicity_filtered_12.csv    # the 12 compounds after toxicity screening
├── docking/
│   ├── config/                     # grid box and settings per target
│   └── results_summary.csv         # binding energies per compound and target
└── figures/                        # interaction diagrams and network plots
```

Adjust this to match what you actually upload.

## Limitations

- Network pharmacology and docking give predictions only. Experimental validation is needed.
- Docking scores depend on the protocol, scoring function and target structure used.
- Some compounds with strong binding affinity may still fail other drug-likeness criteria, so affinity alone does not make a lead.

## Licence and citation

The paper is open access. Check the article page for its licence terms, and cite the paper above if you use this material.

## Contact

Prathiksha H | B.Tech Biotechnology, NMAM Institute of Technology, Nitte
[Email] | [LinkedIn URL]
