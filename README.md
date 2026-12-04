# myeloma-mabs-fbc-seq

## Summary

**Scope.** Explore whole-cell phage display NGS data to identify putative binders to myeloma cells, use those sequences for structure modeling, and propose in silico affinity-matured variants for retesting in vitro.

**Status.** Sections 1 and 2 (data analysis and comparison to the paper) run on public data. Section 3 (AlphaFold modeling and variant design) is an extension of the paper, not something the paper did. Section 4 (wet-lab validation) is a proposed plan; nothing in it has been run.

## Dataset

**Paper.** Cyr MG, Wilson HD, Spierling A-L, Chang J, Peng H, Steinberger P, Rader C. *Concerted antibody and antigen discovery by differential whole-cell phage display selections and multi-omic target deconvolution.* J Mol Biol 2023; 435(10): 168085. [doi:10.1016/j.jmb.2023.168085](https://doi.org/10.1016/j.jmb.2023.168085), [full text (PMC10148915)](https://pmc.ncbi.nlm.nih.gov/articles/PMC10148915/).

**Data.** GEO [GSE222897](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE222897) (four processed DESeq2 tables and a small per-sample RAW archive). Raw reads are in SRA PRJNA923794 and are not used here. The authors' R code is at [hedawils/FBCseq](https://github.com/hedawils/FBCseq).

**Goal of the paper.** Find antibodies that bind multiple myeloma cells but not healthy blood cells, without choosing the target antigen in advance. The antigens were identified afterwards. Three were validated: PTPRG, ICAM1 and CADM1.

### Library strategy

The paper uses a **naive chimeric rabbit/human Fab library** in the phagemid pC3Csort. Naive means the rabbits were not immunized. The paper cites earlier work for how the library was built, so the construction below is the standard approach for Fab-phage libraries, not the paper's own description:

- Rabbit VH and VL are amplified separately with specific primers and cloned into a dicistronic phagemid. Because the two repertoires are not paired in the source, every VH-VL pairing is random.
- One chain is signal peptide, VL, CL (secreted); the other is signal peptide, VH, CH1, fused to the phage coat protein pIII. Both go to the *E. coli* periplasm, where the oxidizing environment and DsbA allow the CH1-CL interchain disulfide to form. The result is a Fab displayed on pIII.
- Helper phage superinfection packages each phagemid into a particle, which links each Fab to the DNA that encodes it. Some particles carry no Fab. These **bald phage** are a main source of background in cell panning, because a cell surface offers far more things to stick to than a protein on a plate or bead.

### Panning strategy

The method is **FBC** (Fab-phage biotinylation and capture), applied here in a differential design.

1. **Round 1, conventional panning.** The library is panned separately on two myeloma cell lines, H929 and U266. Eluted phage infect *E. coli*, and the two outputs are pooled and reamplified into the round 2 input.
2. **Biotinylation.** Round 2 phage are treated with Sortase A and Gly3-biotin (10^11 phage/µL, 10 µM Sortase A, 250 µM Gly3-biotin, 15 min, 37°C). Sortase cuts at its recognition motif (LPXTG in general) and attaches biotin. Only phage whose Fab carries the engineered tag are labeled, so bald phage stay unlabeled. The paper does not say which chain carries the tag.
3. **Round 2, FBC panning, in triplicate.** The biotinylated pool is panned in parallel on H929, U266 and **healthy donor PBMCs** as the non-target control (9 pans). There is no PBMC depletion step before round 1. PBMCs are a parallel arm, and the comparison is done afterwards by sequencing.
4. **Capture.** After elution, streptavidin captures biotinylated phage. Bald phage are lost. Captured phage infect *E. coli*.

![Panning strategy](figures/panning_strategy.png)

### NGS output

Only the **round 2 outputs** were sequenced: the input library and round 1 were not. Rabbit VH was PCR-amplified from each of the 9 round 2 replicates and sequenced on a MiSeq, single-end, 150 cycles. Reads cover the heavy-chain CDR3 (HCDR3), not the whole VH. HCDR3 amino acid sequences were counted per replicate and compared between myeloma and PBMC outputs with DESeq2. **The HCDR3 count tables are the starting point for the analysis below.**

A pilot experiment on HEK293 cells with doxycycline-inducible ROR1 (ROR1 is a receptor tyrosine kinase overexpressed in several cancers; here it is a proof-of-concept antigen, not a myeloma marker) follows the same two-round design and compares FBC with conventional panning. Three known anti-ROR1 clones were spiked in as reporters.

## Analysis

All notebooks are in `notebooks/` and read the tidy table written by notebook 02.

### 1. Pre-analysis and comparison to the paper

**Step 1. Tidy the GEO tables (notebook 02).** Reads the four processed DESeq2 tables (H929 vs PBMC, U266 vs PBMC, and the ROR1 pilot with FBC and with conventional panning) and saves one table with columns `comparison`, `hcdr3`, `log2fc`, `padj`, `pvalue`, `base_mean`, `length`.

**Step 2. Which HCDR3s are enriched on myeloma cells (figures 1 and 2).** Each dot is one HCDR3. Right means more abundant in the myeloma output, up means more significant. The top 12 enriched HCDR3 amino acid sequences are labeled.

![H929 vs PBMC volcano](figures/fig01_volcano_H929_vs_PBMC.png)

**Figure 1.** Each dot is one HCDR3 (heavy-chain CDR3) amino acid sequence: x is log2 fold change in abundance (H929 / healthy PBMC), y is -log10 adjusted p value (DESeq2). Purple dots pass both dashed cutoffs (log2 fold change of at least 3, adjusted p of at most 1e-4); labels with leader lines show the 12 most significant, colored by the amino acid scheme.

![U266 vs PBMC volcano](figures/fig02_volcano_U266_vs_PBMC.png)

**Figure 2.** Same as Figure 1 for U266 myeloma cells versus healthy PBMCs.


**Step 3. Do both cell lines select the same clones? (figure 3).** HCDR3s in the upper right bind both lines and avoid PBMCs. HCDR3s along one axis are specific to one line.

![H929 vs U266](figures/fig03_h929_vs_u266_specificity_scatter.png)

**Figure 3.** Each dot is an HCDR3 seen in both comparisons: x is log2 fold change on H929, y on U266, and dashed lines mark the cutoff of 3. Upper right (yellow) is enriched on both lines; lower right (purple) is H929 only; upper left (red) is U266 only; grey is not enriched (cutoffs also require adjusted p of at most 1e-4).


**Step 4. What do enriched HCDR3s look like? (figures 4 to 6).** Length distribution, amino acid logos per myeloma cell line (relative to the library background), and a pooled amino acid logo at the most common length. Amino acids use the standard chemistry coloring (polar green, neutral purple, basic blue, acidic red, hydrophobic black).

![HCDR3 length](figures/fig04_hcdr3_length_distribution.png)

**Figure 4.** Share of HCDR3s at each length (amino acids) for all HCDR3s tested (grey) and the HCDR3s enriched on H929 or U266 (purple). A shift between the bars means enriched binders favor longer or shorter HCDR3s than the library.

![Amino acid logos by cell line](figures/fig05_amino_acid_composition.png)

**Figure 5.** Amino acid logos of the enriched HCDR3s of each line's most common length; letter height is information (bits) relative to the amino acid composition of all HCDR3s tested, so tall letters are over-represented at that position.

![Sequence logo](figures/fig06_hcdr3_sequence_logo.png)

**Figure 6.** Amino acid logo of the pooled enriched HCDR3s (both lines) at the most common length; letter height is information (bits) versus a uniform background, so tall letters mark conserved positions.


**Step 5. Does FBC beat conventional panning? (figure 7).** In the ROR1 pilot, FBC gives far more enriched HCDR3s than conventional panning (119 vs 1 at log2 fold change of at least 1 and adjusted p of at most 0.05).

![ROR1 pilot](figures/fig07_ror1_pilot_fbc_vs_conventional.png)

**Figure 7.** ROR1-positive versus ROR1-negative HEK293 panning outputs for FBC (left) and conventional panning (right), with the same axes and dashed cutoffs as Figure 1. Purple dots are enriched on ROR1-positive cells and are all labeled with their HCDR3 sequence.


**Step 6. Sequence liabilities (figure 8).** Simple rule-based flags: N-linked glycosylation motif, unpaired cysteine, deamidation (NG) and isomerization (DG) hotspots, oxidation-prone residues.

![Sequence liabilities](figures/fig08_sequence_liabilities.png)

**Figure 8.** Share of enriched HCDR3s carrying each rule-based liability flag (glycosylation motif, unpaired cysteine, NG, DG, M or W); the title gives the share with no flags.


**Comparison to the paper.** The paper prioritized 151 non-redundant HCDR3s using three filters (differential abundance, adjusted significance, and a minimum abundance in the myeloma outputs), recovered 55 binders as unique Fabs, and characterized 14 in four reactivity clusters. Our hit thresholds (`LOG2FC_MIN`, `PADJ_MAX` in each figure notebook) are an interpretation of the paper's cutoffs; check that the counts are close to the paper's Figure 2.

### 2. Sequences to model

**What we did.** The NGS only read HCDR3, so it cannot give us full antibodies. The authors recovered full Fabs another way: for each prioritized HCDR3 they designed a primer specific to it and ran around-the-horn PCR on the round 2 phagemid DNA from the myeloma panning outputs. Because VH and VL sit on the same phagemid, the amplified phagemid carries the paired light chain. They cloned and expressed these Fabs and screened them for binding. The paper's supplement lists the resulting full heavy and light chain sequences for 15 clones, the target antigen of each (Table S1: PTPRG, GARS, CADM1 or ICAM1, with none listed for HW-8 and TH9-022), and SPR data for the five anti-PTPRG Fabs (Supplemental Figure 5).

Notebook 20 parses the supplement and extracts each clone's rabbit VH and VL (the HCDR3s it finds match the paper's identifiers); the antigen for each clone is typed in from Table S1. The five anti-PTPRG clones (HW-1, HW-17, HW-25, HW-42, HW-70) are the set for which modeling can be checked against measured affinities. For the rest of the HCDR3 pool, only HCDR3 is known, with no antigen or light chain. One HCDR3 can sit with different light chains in the selected pool, so a recovered VL is a real, tested partner but not necessarily the only one.

For AlphaFold, notebook 22 then takes each clone's VH and VL amino acid sequences plus the amino acid sequence of its antigen's extracellular domain (from UniProt) and writes them as inputs. Eight clones were run on AlphaFold Server (PTPRG x5, CADM1 x2, ICAM1 x1); the five GARS clones were skipped because GARS is an intracellular enzyme with no extracellular domain.

### 3. Structure modeling and variant design

This section is an extension of the paper, and AlphaFold antibody-antigen predictions should be treated as hypotheses.

**Step 7. Fv models (notebook 21).** ImmuneBuilder builds VH+VL structures on a laptop CPU. It is trained on human and mouse antibodies, and HCDR3 is the least accurate loop, so the notebook reports the model's own error estimate for HCDR3.

![Fv model HCDR3 error](figures/fig21_fv_model_hcdr3_error.png)

**Figure 9.** Each dot is one clone: x is HCDR3 length, y is ImmuneBuilder's mean predicted error for the HCDR3 (Å), and color is its predicted error over the whole VH. Higher means a less reliable model.


**Step 8. Antibody-antigen complexes (notebooks 22 and 23).** Notebook 22 writes inputs for AlphaFold Server: three protein chains per job (the antibody's VH, its VL, and the antigen's extracellular domain from UniProt). The variable domains are enough because the antigen contact comes from them, and AlphaFold predicts the antibody-antigen docking pose rather than adding any missing sequence. Notebook 23 summarizes ipTM (interface confidence) per clone. The test: do the five anti-PTPRG clones get consistent epitopes, and do clones from different competition clusters get different ones?

![AlphaFold interface confidence](figures/fig23_alphafold_interface_confidence.png)

**Figure 10.** ipTM (interface predicted TM-score) of the best AlphaFold 3 model per clone, with a dashed line at 0.6. Higher means more confidence in the antibody-antigen interface.


**Step 9. Next-round library design (notebook 30).** Builds a position-specific amino acid profile from the enriched HCDR3s at the most common length, blends it with the background profile to keep diversity, samples designs, removes sequence liabilities and ranks them. The output (`data/processed/designed_hcdr3_candidates.csv`) can feed either a biased panning library or direct synthesis.

![Position-specific amino acid profile](figures/fig30_next_library_position_profile.png)

**Figure 11.** Heatmap of amino acid frequency (%, color) at each HCDR3 position among enriched HCDR3s of the most common length, weighted by enrichment. This profile drives the next-round library design.


### 4. Proposed validation (not yet run)

1. Synthesize selected VH/VL designs and clone onto a human IgG1 scaffold (rabbit variable domains on human constant domains, as in the paper).
2. Express in Expi293 cells and capture on Protein A.
3. Measure IgG concentration by BLI against a standard.
4. Normalize concentrations with an automated liquid handler and rearray the antibodies.
5. Run dilution series for EC50 by ELISA.
6. Measure affinity by SPR.

## Caveats

- Abundance in a panning output depends on affinity, antigen density, display level and phage growth. In the paper there was little relationship between abundance and whether a clone was a validated binder (55 of the 141 targeted HCDR3 clusters, 39%, were recovered as myeloma-binding Fabs). Enrichment is a filter, not an affinity ranking.
- The bulk HCDR3 pool has no antigen labels, so only the 15 characterized clones can be modeled against a known target.
- AlphaFold does not predict affinity. Ranking variants by structure-derived scores is exploratory until it is tested against measured data.

## Setup

    conda create -n fbcseq python=3.11
    conda activate fbcseq
    python -m pip install -r requirements.txt

Data go in `data/raw/` (not tracked by git). Notebook order is in `notebooks/00_start_here.ipynb`.
