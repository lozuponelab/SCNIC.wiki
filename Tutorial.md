# Basic SCNIC Tutorial

The tutorial below is intended to familiarize users with the strengths and weaknesses of running SCNIC on their data. This tutorial also assumes that SCNIC has already been [installed](https://github.com/lozuponelab/SCNIC/wiki/Installation). 

## Download needed files 

The data used for this tutorial was taken from another Lozupone lab project that investigated the impacts of dietary fiber and fat on _C. difficile_ infection and the gut microbiome after antibiotic challenge in a murine model. For additional information, see the [associated publication](https://pubmed.ncbi.nlm.nih.gov/41907412/) and [GitHub repository](https://github.com/madiapgar/diet_mouse_cdiff).

**Tutorial data is uploaded to the SCNIC Github repository [here](https://github.com/lozuponelab/SCNIC/tree/dev_MA_2026/tutorial). Specifically, the following two files will need to be downloaded:** 

**1. [`bile-acid.biom`](https://github.com/lozuponelab/SCNIC/raw/refs/heads/dev_MA_2026/tutorial/bile-acid.biom)**

**2. [`mouse-cecal-genera.biom`](https://github.com/lozuponelab/SCNIC/raw/refs/heads/dev_MA_2026/tutorial/mouse-cecal-genera.biom)** 

## `within` correlation calculations
SCNIC can be run on ASVs, OTUs, or a specific taxonomic level (bonus: feature tables composed of targeted/untargeted metabolomics concentrations can be used too but we'll talk more about that later). Running SCNIC on ASVs/OTUs would be the most taxonomically precise but typically their tables are more sparse (i.e. you have more zeros). For the purposes of this exercise, I've collapsed the OTU table to genus-level features so that the outputs will be more informative.

Since this tutorial uses compositional microbiome data, we'll run SCNIC `within` using `sparcc` as the correlation method to calculate pairwise comparisons between all genera. When you run the following command, you will most likely get a warning from SparCC saying that some OTUs only have one unique permutation. For now, say that you would like to continue since we'll be addressing this issue later in the tutorial. 

> [!TIP]
> If we wanted to use any of the other correlation methods (`spearman`, `pearson`, or `kendall`), _our input table would need to be rarefied or normalized_!

```bash
scnic within --input_loc tutorial/mouse-cecal-genera.biom \
             --output_loc scnic-genera/within/ \
             --correl_method sparcc \
             --procs 2 \
             --verbose
```

For the purposes of this exercise, let's see what happens when we run SCNIC `within` using `spearman` as the correlation method instead. 

```bash
scnic within --input_loc tutorial/mouse-cecal-genera.biom \
             --output_loc scnic-genera/within-spearman/ \
             --correl_method spearman \
             --p_adjust fdr_bh \
             --procs 2 \
             --verbose
```

Now when we look at `scnic-genera/within-spearman/within_spearman_correls.txt` we have two new columns, one with the raw p-values and the other with the Benjamini and Hochberg FDR adjusted p-values. So we now know that the `sparcc` method doesn't return p-values but `spearman` does. 

We chose to run SCNIC `within` on an input table where the ASVs had been collapsed to the genus-level which decreases sparsity of the data, even if we also lose some precision. However, we didn't check how sparse the data was even after collapsing to the genus-level and we got a warning from `sparcc` related to 6 OTUs that only have one unique permutation. To further decrease sparsity of the data, what if we required each genus to be found in at least 30% (0.3) of samples to be included in our correlation analysis? 

Let's rerun SCNIC `within` using `sparcc` and altering the `--prevalence` flag to filter out observations that are present in less than 30% of samples and see if it throws any warnings this time. 

> [!IMPORTANT]
> Prevalence filtering of 30% (or 0.3) was chosen because it works well with this dataset and example. It is **NOT** the reccommended value for all prevalence filtering in SCNIC! Please choose an appropriate value for your particular dataset!

```bash
scnic within --input_loc tutorial/mouse-cecal-genera.biom \
             --output_loc scnic-genera/within-prev0.3/ \
             --correl_method sparcc \
             --prevalence 0.3 \
             --procs 2 \
             --verbose
```

Since no warnings were thrown from SparCC when we used our `--prevalence` filter, we should proceed with our analysis using those correlations for module creation. 

## Module assembly 
Next, let's take our correlation outputs from running SCNIC `within` to generate modules. These modules are created using **only** positive correlation values and require a minimum r-value threshold (`--min_r`).

> [!TIP]
> Using a higher r-value threshold (closer to 1) will produce more strongly connected modules but with fewer features while a lower value (closer to 0) will produce more loosely connected modules that contain more of the features. 

In total, SCNIC `modules` does three separate things:
1. Defines modules using the correlation information and produces a `modules.txt` file describing the results (i.e. which genus is in which module?)
2. Generates a collapsed feature table where the counts of all features that were in the same module are summed and appended to the end
3. Produces `.gml` file displaying the network along with network edge and node tables (`.txt`) that can be opened in network visualization software such as [cytoscape](https://web.cytoscape.org/)

Let's see what genera are in the modules when we use our `scnic-genera/within-prev0.3/within_sparcc_correls.txt` where we applied 30% prevalence filtering to decrease sparsity. We're also going to use the `naive` method for module creation which applies the shared minimum distance (SMD) algorithm with a base r-value threshold of 0.3. 

```bash
scnic modules --input_loc scnic-genera/within-prev0.3/within_sparcc_correls.txt \
              --output_loc scnic-genera/modules-naive/ \
              --min_r 0.3 \
              --method naive \
              --prefix genus_module \
              --table_loc tutorial/mouse-cecal-genera.biom \
              --verbose
```

After this initial run of SCNIC `modules`, does it appear that p-values are vital to module creation? No, but specifying a minimum r-value threshold is! This was an intentional choice made to ensure that modules are created based off effect size rather than correlation significance. 

We can also visualize the correlation network for the modules we assembled above by uploading our edge and node tables to [cytoscape](https://web.cytoscape.org/). Genera are colored by module, with gray genera not belonging to any module. The lines connecting genera indicate the strength of the correlation with white being closer to 0.3 and dark purple being closer to 0.7 (remember our minimum r-value threshold was set to 0.3).
<img width="1394" height="534" alt="genera_modules_prev0 3_v2" src="https://github.com/user-attachments/assets/de38b32c-b503-4ca1-9653-15d5785aedfd" />
