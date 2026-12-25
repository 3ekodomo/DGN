# Topic 22: Network Pharmacology & Bioinformatics in द्रव्यगुण

> **Syllabus Priority:** Must Know (`MK`) | **Exam Focus:** 5-Mark SAQ & 1-Mark MCQ

---

## 1. Learning Objectives (NCISM)
1. Contrast the **Multi-Component – Multi-Target – Multi-Pathway** Network Pharmacology paradigm with the reductionist *One-Drug – One-Target* model (`MK`).
2. Explain the **8-step Network Pharmacology workflow** in detail (`MK`).
3. Describe essential **Bioinformatics Databases & Software Tools** (**IMPPAT, PubChem, ChEMBL, SwissADME, SwissTargetPrediction, STITCH, GeneCards, OMIM, DisGeNET, STRING, Cytoscape, DAVID/KEGG/GO, AutoDock Vina**) (`MK`).
4. Illustrate a **worked Ayurvedic example** (**हरिद्रा** / **त्रिफला** in **प्रमेह**) and discuss limitations and future scope (**आयुर्जेनोमिक्स**) (`MK`).

---

## 2. Network Pharmacology Paradigm

Coined by **Andrew L. Hopkins (2007/2008)**, **Network Pharmacology** integrates systems biology, polypharmacology, and bioinformatics to decode how multi-component drugs interact with complex biological networks.

| Feature | Conventional Reductionist Model | Network Pharmacology Paradigm |
| :--- | :--- | :--- |
| **Core Principle** | *One Drug – One Target – One Disease* ("Magic Bullet") | **Multi-Component – Multi-Target – Multi-Pathway** |
| **Drug Nature** | Single isolated synthetic molecule | Single herb or polyherbal formulation (**योग**) |
| **Pathology View** | Single-gene/single-protein defect | Complex interconnected disease network (**सम्प्राप्ति**) |
| **Ayurvedic Correlation** | Isolated **सत्त्व** / single-target action | **समुदाय प्रभाव** (synergistic action of **द्रव्य-गुण-कर्म**) |
| **Clinical Relevance** | Prone to drug resistance and off-target ADRs | Ideal for chronic multifactorial diseases (**प्रमेह, आमवात, हृद्रोग**) |

---

## 3. Step-by-Step Network Pharmacology Workflow (8 Steps — 5-Mark SAQ Ready)

### Step 1: Phytochemical Retrieval & ADME / Drug-Likeness Screening
* Collect all known phytoconstituents of the Ayurvedic **द्रव्य** from **IMPPAT**, **TCMSP**, **KNApSAcK**, or **PubChem** (retrieve canonical SMILES and 2D/3D SDF structures).
* Screen compounds for pharmacokinetic viability using **SwissADME** or **TCMSP**:
  * **Lipinski's Rule of Five:** Molecular Weight ($\text{MW} \le 500\text{ Da}$), Lipophilicity ($\text{LogP} \le 5$), Hydrogen Bond Donors ($\text{HBD} \le 5$), Hydrogen Bond Acceptors ($\text{HBA} \le 10$) (maximum 1 violation permitted).
  * **Oral Bioavailability ($\text{OB} \ge 30\%$)** and **Drug-Likeness ($\text{DL} \ge 0.18$)**.

### Step 2: Target Prediction of Active Phytoconstituents
* Predict putative human protein targets for screened compounds using ligand-based similarity or reverse docking tools: **SwissTargetPrediction**, **STITCH**, **BindingDB**, or **SEA** (Similarity Ensemble Approach).
* Standardize all protein names to official **UniProt** / **HUGO Gene Symbols** (*Homo sapiens*).

### Step 3: Disease-Related Gene Collection
* Retrieve human genes associated with the target disease (e.g., Type 2 Diabetes Mellitus / **प्रमेह**) from **GeneCards**, **OMIM**, **DisGeNET**, and **TTD** (Therapeutic Target Database); merge lists and remove duplicates.

### Step 4: Intersection / Common Target Identification
* Intersect *Active Compound Targets* with *Disease-Associated Genes* using Venn diagram tools (e.g., **Venny 2.1**). Overlapping genes represent potential therapeutic targets of the **द्रव्य**.

### Step 5: Protein–Protein Interaction (PPI) Network Construction
* Upload overlapping targets to the **STRING** database (*Homo sapiens*, minimum required interaction confidence score $\ge 0.4$ medium or $\ge 0.7$ high). Export the PPI interaction table (TSV) for topological analysis.

### Step 6: Network Visualization & Topological Analysis (Cytoscape)
* Import the PPI network and *Herb–Compound–Target–Pathway* data into **Cytoscape** software.
* Calculate topological metrics (**Degree, Betweenness Centrality, Closeness Centrality**) using **NetworkAnalyzer** / **CytoHubba** to identify **Hub Genes** (e.g., *AKT1, TP53, TNF, IL6*) and **MCODE** to detect densely connected functional modules.

### Step 7: Gene Ontology (GO) & KEGG Pathway Enrichment
* Submit common/hub targets to **DAVID**, **Metascape**, or **ShinyGO** (statistical significance threshold $p < 0.05$ / $\text{FDR} < 0.05$).
* **GO Enrichment:** Classifies targets into **Biological Process (BP)**, **Molecular Function (MF)**, and **Cellular Component (CC)**.
* **KEGG Pathway Analysis:** Maps targets to signaling cascades (e.g., *PI3K-Akt, MAPK, NF-$\kappa$B, Insulin signaling*).

### Step 8: Molecular Docking & Molecular Dynamics (MD) Validation
* Download 3D X-ray/cryo-EM crystal structures of hub target proteins from **RCSB PDB**; prepare receptor (remove water/heteroatoms, add polar hydrogens) and ligand (energy minimization).
* Perform molecular docking using **AutoDock Vina** to calculate **binding affinity ($\Delta G$ in $\text{kcal/mol}$)** and visualize hydrogen bonds/hydrophobic interactions (Discovery Studio / PyMOL).
* Optionally validate complex stability over 50–100 ns via **Molecular Dynamics (MD)** simulation (**GROMACS / Desmond**), evaluating **RMSD** (Root Mean Square Deviation) and **RMSF** (Root Mean Square Fluctuation).

---

## 4. Essential Bioinformatics Databases & Tools (High-Yield Table)

| Tool / Database | Category | Specific Function in द्रव्यगुण Research |
| :--- | :--- | :--- |
| **IMPPAT** | Indian Medicinal Plants DB | *Indian Medicinal Plants, Phytochemistry And Therapeutics* (IMSc Chennai); curates **4,000+ Indian herbs & 17,000+ phytochemicals** with ADME & target data |
| **PubChem / ChEMBL** | Chemical & Bioactivity DBs | Retrieve 2D/3D structures (SMILES/SDF), physicochemical properties, and experimental bioassay data |
| **SwissADME** | Pharmacokinetic Predictor | Evaluates **Lipinski's Rule of Five**, GI absorption, BBB permeation, and CYP450 inhibition |
| **SwissTargetPrediction / STITCH** | Target Prediction Tools | Predict human protein targets of small molecules via 2D/3D structural similarity and chemical–protein interaction networks |
| **GeneCards / OMIM / DisGeNET** | Disease Gene Repositories | Comprehensive databases of human genes linked to specific diseases and phenotypes |
| **STRING** | PPI Database | *Search Tool for the Retrieval of Interacting Genes/Proteins*; builds **Protein–Protein Interaction (PPI)** networks |
| **Cytoscape** | Network Analysis Software | Open-source platform to construct, visualize, and analyze **Compound–Target–Pathway** & PPI networks (plugins: **CytoHubba, MCODE**) |
| **DAVID / KEGG / GO** | Enrichment & Pathway Tools | Functional annotation (**GO**: BP, MF, CC) and biological pathway mapping (**KEGG**) |
| **RCSB PDB** | 3D Protein Structure Bank | Provides X-ray/cryo-EM 3D structures of target receptors for docking |
| **AutoDock Vina** | Molecular Docking Software | Predicts ligand–receptor binding pose and **binding affinity ($\Delta G$ in $\text{kcal/mol}$)** |

### Key Cytoscape Topological Parameters & Clustering
* **Degree Centrality:** Number of direct edges connected to a node; high-degree nodes represent **Hub Targets** or **Key Bioactive Compounds**.
* **Betweenness Centrality:** Measures how frequently a node lies on the shortest path between other nodes (identifies critical **bottleneck/bridge** proteins).
* **Closeness Centrality:** Measures how close a node is to all other nodes in the network (indicates rapid information/signal propagation).
* **MCODE (Molecular Complex Detection):** Cytoscape plugin that identifies densely connected sub-networks (protein complexes/functional modules) within large PPI networks.

---

## 5. Worked Ayurvedic Example: हरिद्रा & त्रिफला in प्रमेह (Type 2 Diabetes Mellitus)

1. **Phytochemical Retrieval & ADME:**
   * From **IMPPAT / PubChem**, extract major constituents of **हरिद्रा** (*Curcuma longa* — *Curcumin, Demethoxycurcumin, Bisdemethoxycurcumin, Ar-turmerone*) and **त्रिफला** (**हरीतकी, बिभीतकी, आमलकी** — *Gallic acid, Ellagic acid, Chebulinic acid, Quercetin*).
   * Filter via **SwissADME** (all pass Lipinski's Rule with $\text{MW} < 500$ and high GI absorption).
2. **Target Prediction & Disease Intersection:**
   * **SwissTargetPrediction** yields $\approx 150$ human targets; **GeneCards / OMIM** yield $\approx 2,500$ **प्रमेह** (Type 2 DM) genes.
   * Venn intersection identifies key overlapping targets: ***PPARG, AKT1, INSR, IRS1, TNF, IL6, PIK3CA, NFKB1***.
3. **STRING & Cytoscape Analysis:**
   * **STRING** PPI network imported into **Cytoscape** (**CytoHubba**) ranks ***AKT1, TNF, IL6, PPARG*** as top hub genes.
4. **KEGG Enrichment & AutoDock Vina Validation:**
   * **DAVID/KEGG** enriches **Insulin signaling pathway**, **PI3K-Akt signaling pathway**, and **AGE-RAGE signaling pathway in diabetic complications**.
   * **AutoDock Vina** confirms strong binding affinity ($\Delta G < -7.5\text{ kcal/mol}$) of **Curcumin** and **Ellagic acid** within the active pockets of *PPARG* and *AKT1*.

---

## 6. Limitations & Future Scope (AI/ML in आयुर्जेनोमिक्स)

### A. Current Limitations
* **In Silico vs. In Vivo Gap:** Computational predictions require experimental *in vitro* and *in vivo* validation.
* **Lack of Quantitative Dose & शोधन Modeling:** Databases rarely account for exact phytochemical concentrations, **अनुपान**, or chemical transformations induced by **शोधन** and **पाक** (decoction/fermentation).
* **Database Bias:** Well-studied proteins (e.g., *TP53, TNF*) appear disproportionately as hub genes.

### B. Future Scope
* **आयुर्जेनोमिक्स (Ayurgenomics):** Integrating **प्रकृति** phenotypes (**वात, पित्त, कफ**) with whole-genome, transcriptomic, and metabolomic profiles for personalized Ayurvedic medicine.
* **AI & Machine Learning:** Deep learning QSAR models for predicting synergistic **संयोग** effects, gut-microbiome biotransformation of **क्वाथ/आसव**, and multi-omics network integration.

---

## 7. Exam Spotlight (5-Mark SAQ & MCQ)

* **5-Mark SAQ:** *"Define Network Pharmacology. Explain its 8-step workflow and the role of IMPPAT, SwissADME, STRING, Cytoscape, and AutoDock Vina in Ayurvedic research."*
* **MCQ:** **IMPPAT** stands for → **Indian Medicinal Plants, Phytochemistry And Therapeutics**.
* **MCQ:** Network Pharmacology was coined by → **Andrew L. Hopkins** (2007/2008).
* **MCQ:** According to **Lipinski's Rule of Five**, Molecular Weight should be → **$\le 500\text{ Da}$** ($\text{LogP} \le 5$, $\text{HBD} \le 5$, $\text{HBA} \le 10$).
* **MCQ:** Database used to construct **Protein–Protein Interaction (PPI)** networks is → **STRING**; open-source software to visualize them is → **Cytoscape**.
* **MCQ:** Cytoscape plugin used to detect densely connected modules is → **MCODE** (and **CytoHubba** for hub genes).
* **MCQ:** **AutoDock Vina** predicts ligand–receptor binding affinity expressed in → **$\text{kcal/mol}$**.

---

## PYQ Summary & Recently Asked Points (2014–2026)
* **Exam Frequency:** 3 total appearances — **LAQ (10M):** 0 | **SAQ (5M):** 0 | **Short Answer (3M):** 0 | **MCQ (1M):** 3
* **Recently Asked (2025–2026 / NCISM RS-7 & RS-5/6):**
  * *[3610 | Page 6 | Question]:* 32. Who introduced Network Pharmacology A. Hopkins B. Yildirim C. Bhushan Patwardhan D. Paolini ***** Page 3 of 3 BAMS - 3610 - DRAVYAGUNA VIGYAN (PHARMACOLOGY AND MATERIA MEDICA- HERBAL) - TP1 ( FEBRUARY-2026 )_OCT-25
  * *[3610 | Page 9 | Question]:* 31. The concept of network pharmacology was proposed by __________ A. Edward B. Hopkins C. J.C.Bose D. Nuton
  * *[3610 | Page 9 | Question]:* 32. Tools and resources that aid in the analysis of data, program such as FASTA and PSI-BLAST is related to ___________ A. Biology B. Biopharmacy C. Bioinformatics D. None of the above a)
