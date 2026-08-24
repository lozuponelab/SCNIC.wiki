# Basic SCNIC Tutorial

this should be loosely based on the (new) `q2-SCNIC` tutorial for consistency purposes!
this should use the cecal data from the cdiff mouse study instead of the gut-to-soil tutorial (since we have paired 16S and metabolomics data from the same day)

**madis to-dos:**

- [X] basic install instructions (link out to full install instructions for further info)
- [ ] add hyperlinks to files needed for tutorial - tell them to download these
- [X] go through `scnic within`
- [ ] go through `scnic between`
- [ ] go through `scnic modules`
- [ ] mention possible follow up steps (i.e ANCOMBC) 

## Install `SCNIC`
If you have not installed SCNIC, do so now via `conda`, `mamba`, or `pixi`. Make sure that you are installing **version 1.0.0** as older versions of SCNIC on bioconda _**will not**_ be compatible with this tutorial!

Follow the appropriate installation instructions below based on your computer's operating system:

<details>
   <summary><b>Linux, WSL, and intel Macs</b></summary>
   <br/>

```bash
## create a separate environment with only scnic and its dependencies installed 
conda create -n scnic-v1.0.0 -c bioconda -c conda-forge scnic==1.0.0

## verify installation was successful 
conda activate scnic-v1.0.0 
scnic --help
```

</details>

<details>
   <summary><b>Apple Silicon Macs</b></summary>
   <br/>

Since some of SCNIC's dependencies do not support the apple silicon architecture, SCNIC will need to be installed with the Rosetta emulator. 
```bash
## create a separate environment with only scnic and its dependencies installed 
CONDA_SUBDIR=osx-64 conda create -n scnic-v1.0.0 -c bioconda -c conda-forge scnic==1.0.0

## verify installation was successful and make sure that the environment continues to use rosetta 
conda activate scnic-v1.0.0 && conda config --env --set subdir osx-64 
scnic --help
```

</details>


## Download needed files 
MADI STILL NEEDS TO UPDATE THIS ONCE FILES ARE PUSHED TO THE REPO

## `within` correlation calculations
SCNIC can be run on ASVs, OTUs, or a specific taxonomic level (bonus: feature tables composed of targeted/untargeted metabolomics concentrations can be used too but we'll talk more about that later). Running SCNIC on ASVs/OTUs would be the most taxonomically precise but typically their tables are more sparse (i.e. you have more zeros). For the purposes of this exercise, I've collapsed the OTU table to genus-level features so that the outputs will be more informative.

Since this tutorial uses compositional microbiome data, we'll run SCNIC `within` using `sparcc` as the correlation method to calculate pairwise comparisons between all genera.

> [!TIP]
> If we wanted to use any of the other correlation methods (`spearman`, `pearson`, or `kendall`), _our input table would need to be rarefied or normalized_!

```bash
scnic within --input_loc mouse-cecal-genera.biom \
             --output_loc scnic-within-genera \
             --correl_method sparcc \
             --procs 2 \
             --verbose
```

> [!NOTE]
> **Question #1: Does the `within_sparcc_correls.txt` file have a p-value column?**
>
> **Answer:** No
>
> Why do you think that is? 

For the purposes of this exercise, let's ignore the fact that this genus-level table isn't rarefied and see what happens when we run SCNIC `within` using `spearman` as the correlation method instead. 

```bash
scnic within --input_loc mouse-cecal-genera.biom \
             --output_loc scnic-within-genera \
             --correl_method spearman \
             --p_adjust fdr_bh \
             --procs 2 \
             --verbose
```

Now when we look at `scnic-within-genera/within_spearman_correls.txt` we have two new columns, one with the raw p-values and the other with the Benjamini and Hochberg FDR adjusted p-values. So we now know that the `sparcc` method doesn't return p-values but `spearman` does. 

> [!NOTE]
> **Question #2: Based on what we found above, do you think p-values are important to module creation?**

We chose to run SCNIC `within` on an input table where the ASVs had been collapsed to the genus-level which decreases sparsity of the data, even if we also lose some precision. However, we didn't check how sparse the data was even after collapsing to the genus-level. To further decrease sparsity of the data, what if we required each genus to be found in at least 5 samples to be included in our correlation analysis? 

Let's rerun SCNIC `within` using `sparcc` including the `--min_sample` flag. 

```bash
scnic within --input_loc mouse-cecal-genera.biom \
             --output_loc scnic-within-genera-min5 \
             --correl_method sparcc \
             --min_sample 5 \ 
             --procs 2 \
             --verbose
```

> [!NOTE]
> **Question #3: Do you think applying the `--min_sample` filter will affect module creation?**

## Module assembly 
Next, let's take our correlation outputs from running SCNIC `within` to generate modules. These modules are created using **only** positive correlation values and require a minimum r-value threshold (`--min_r`).

> [!TIP]
> Using a higher r-value threshold (closer to 1) will produce more strongly connected modules but with fewer features while a lower value (closer to 0) will produce more loosely connected modules that contain more of the features. 

In total, SCNIC `modules` does three separate things:
1. Defines modules using the correlation information and produces a `modules.txt` file describing the results (i.e. which genus is in which module?)
2. Generates a collapsed feature table where the counts of all features that were in the same module are summed and appended to the end
3. Produces a `.gml` file displaying the network that can be opened in network visualization software such as cytoscape

Let's see what genera are in the modules when we use our `scnic-within-genera/within_sparcc_correls.txt` where we didn't apply any filters. We're also going to use the `naive` method for module creation which applies the shared minimum distance (SMD) algorithm with a base r-value threshold of 0.3. 

```bash
scnic modules --input_loc scnic-within-genera/within_sparcc_correls.txt \
              --output_loc scnic-modules-genera \
              --min_r 0.3 \
              --method naive \
              --table_loc mouse-cecal-genera.biom \
              --verbose
```

After this initial run of SCNIC `modules`, do you think you could go back and answer **Question #2** above? It appears that p-values are not vital to module creation....MADI ADD EXPLANATION HERE!!

> [!NOTE]
> **Question #4: What happens to the modules when you rerun SCNIC `modules` with a `--min_r` of 0.8? What about 0.1 or 0.5? Are the same genera included?**

Now let's run SCNIC `modules` using our filtered correlations (where each genera must be found in at least 5 samples to be included) so we can answer **Question #3**. 

```bash
scnic modules --input_loc scnic-within-genera-min5/within_sparcc_correls.txt \
              --output_loc scnic-modules-genera \
              --min_r 0.3 \
              --method naive \
              --table_loc mouse-cecal-genera.biom \
              --verbose
```

> [!NOTE]
> **Question #5: Are the modules similar if you run SCNIC `modules` using the `louvain` or `k_cliques` methods instead of `naive`?**


## `between` correlation calculations

## Next steps 
