# Basic SCNIC Tutorial

The tutorial below is intended to familiarize users with the strengths and weaknesses of running SCNIC on their data. Anyone following it is encouraged to contemplate the questions posed throughout the tutorial. 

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
The data used for this tutorial was taken from another Lozupone lab project that investigated the impacts of dietary fiber and fat on _C. difficile_ infection and the gut microbiome after antibiotic challenge in a murine model. For additional information, see the [associated publication](https://pubmed.ncbi.nlm.nih.gov/41907412/) and [GitHub repository](https://github.com/madiapgar/diet_mouse_cdiff).

**Tutorial data is uploaded to the SCNIC Github repository [here](https://github.com/lozuponelab/SCNIC/tree/dev_MA_2026/tutorial). Specifically, the following two files will need to be downloaded:** 

**1. [`bile-acid.biom`](https://github.com/lozuponelab/SCNIC/raw/refs/heads/dev_MA_2026/tutorial/bile-acid.biom)**

**2. [`mouse-cecal-genera.biom`](https://github.com/lozuponelab/SCNIC/raw/refs/heads/dev_MA_2026/tutorial/mouse-cecal-genera.biom)** 

## `within` correlation calculations
SCNIC can be run on ASVs, OTUs, or a specific taxonomic level (bonus: feature tables composed of targeted/untargeted metabolomics concentrations can be used too but we'll talk more about that later). Running SCNIC on ASVs/OTUs would be the most taxonomically precise but typically their tables are more sparse (i.e. you have more zeros). For the purposes of this exercise, I've collapsed the OTU table to genus-level features so that the outputs will be more informative.

Since this tutorial uses compositional microbiome data, we'll run SCNIC `within` using `sparcc` as the correlation method to calculate pairwise comparisons between all genera.

> [!TIP]
> If we wanted to use any of the other correlation methods (`spearman`, `pearson`, or `kendall`), _our input table would need to be rarefied or normalized_!

```bash
scnic within --input_loc tutorial/mouse-cecal-genera.biom \
             --output_loc scnic-genera/within/ \
             --correl_method sparcc \
             --procs 2 \
             --verbose
```

> [!NOTE]
> **Question #1: Does the `within_sparcc_correls.txt` file have a p-value column?**
>
> <details>
>     <summary><b>Answer:</b></summary>
>
> No! Why do you think that is?
>
> _**Explanation:** Calculating correlations using `sparcc` only returns the effect size (r-value) rather than correlation significance because the SparCC algorithm can't calculate p-values analytically. If desired, you can include the `--sparcc_p` flag and number of bootstraps (minimum of 1000) to generate bootstrap tables, compute pseudo-correlations, and extract the adjusted p-values. Be warned; the process of calculating p-values in this manner drastically increases compute time! Although, I would also argue that p-values may not be necessary for this context._
>
> </details>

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

> [!NOTE]
> **Question #2: Based on what we found above, do you think p-values are important to module creation?**
> <details>
>     <summary><b>Answer:</b></summary>
>
> Also, no!
>
> _**Explanation:** SCNIC doesn't actually support module creation based off of p-values and solely relies on effect size (r-value)._
>
> </details>

We chose to run SCNIC `within` on an input table where the ASVs had been collapsed to the genus-level which decreases sparsity of the data, even if we also lose some precision. However, we didn't check how sparse the data was even after collapsing to the genus-level. To further decrease sparsity of the data, what if we required each genus to be found in at least 5 samples to be included in our correlation analysis? 

Let's rerun SCNIC `within` using `sparcc` including the `--min_sample` flag. 

```bash
scnic within --input_loc tutorial/mouse-cecal-genera.biom \
             --output_loc scnic-genera/within-min5/ \
             --correl_method sparcc \
             --min_sample 5 \
             --procs 2 \
             --verbose
```

> [!NOTE]
> **Question #3: Do you think applying the `--min_sample` filter will affect module creation?**
> <details>
>     <summary><b>Answer:</b></summary>
>
> Yes, but to what degree will depend on the overall sparsity of your data. 
>
> _**Explanation:** As a rule of thumb, if your correlation calculations throw a warning related to sparse features, you should re-run SCNIC `within` with varying `--min_sample` cutoffs and proceed with the one that fits your data the best (or at least alleviates the warnings)._
>
> </details>

## Module assembly 
Next, let's take our correlation outputs from running SCNIC `within` to generate modules. These modules are created using **only** positive correlation values and require a minimum r-value threshold (`--min_r`).

> [!TIP]
> Using a higher r-value threshold (closer to 1) will produce more strongly connected modules but with fewer features while a lower value (closer to 0) will produce more loosely connected modules that contain more of the features. 

In total, SCNIC `modules` does three separate things:
1. Defines modules using the correlation information and produces a `modules.txt` file describing the results (i.e. which genus is in which module?)
2. Generates a collapsed feature table where the counts of all features that were in the same module are summed and appended to the end
3. Produces a `.gml` file displaying the network that can be opened in network visualization software such as cytoscape

Let's see what genera are in the modules when we use our `scnic-genera/within/within_sparcc_correls.txt` where we didn't apply any filters. We're also going to use the `naive` method for module creation which applies the shared minimum distance (SMD) algorithm with a base r-value threshold of 0.3. 

```bash
scnic modules --input_loc scnic-genera/within/within_sparcc_correls.txt \
              --output_loc scnic-genera/modules/ \
              --min_r 0.3 \
              --method naive \
              --prefix genus_module \
              --table_loc tutorial/mouse-cecal-genera.biom \
              --verbose
```

After this initial run of SCNIC `modules`, do you think you could go back and answer **Question #2** above? It appears that p-values are not vital to module creation but specifying a minimum r-value threshold is! This was an intentional choice made to ensure that modules are created based off effect size rather than correlation significance. 

> [!NOTE]
> **Question #4: What happens to the modules when you rerun SCNIC `modules` with a `--min_r` of 0.8? What about 0.1 or 0.5? Are the same genera included?**

Now let's run SCNIC `modules` using our filtered correlations (where each genera must be found in at least 5 samples to be included) so we can answer **Question #3**. 

```bash
scnic modules --input_loc scnic-genera/within-min5/within_sparcc_correls.txt \
              --output_loc scnic-genera/modules-min5/ \
              --min_r 0.3 \
              --method naive \
              --prefix genus_module \
              --table_loc tutorial/mouse-cecal-genera.biom \
              --verbose
```

> [!NOTE]
> **Question #5: Are the modules similar if you run SCNIC `modules` using the `louvain` or `k_cliques` methods instead of `naive`?**

## `between` correlation calculations
What if we wanted to compare the newly formed genus-level modules to another dataset taken from the same samples? Thankfully, the project that produced the OTU table we're using above also quantified cecal bile acids on the same samples. Before we can compare the genus-level modules to bile acid concentration, we'll need to use SCNIC to calculate correlations `within` and generate `modules` of bile acids. 

While `sparcc` was written for compositional microbiome data, we may have some success using it to calculate correlations between bile acids since the data is also fairly sparse. 

```bash
scnic within --input_loc tutorial/bile-acid.biom \
             --output_loc scnic-bile-acid/within/ \
             --correl_method sparcc \
             --procs 2 \
             --verbose
``` 

And then we'll create modules based on the correlations output above.

```bash
scnic modules --input_loc scnic-bile-acid/within/within_sparcc_correls.txt \
              --output_loc scnic-bile-acid/modules/ \
              --min_r 0.3 \
              --method naive \
              --prefix bile_acid_module \
              --table_loc tutorial/bile-acid.biom \
              --verbose
```

> [!NOTE]
> **Question #6: What do you notice about the contents of the bile acid modules? Are the bile acids related to each other?**

Now we can finally calculate pairwise correlations between the genus-level and bile acid modules we generated using their output `collapsed.biom` tables. Since `sparcc` doesn't support the kind of correlation comparisons we'll be doing, we'll have to use `spearman` instead. 

```bash
scnic between --table1 scnic-genera/modules/collapsed.biom \
              --table2 scnic-bile-acid/modules/collapsed.biom \
              --output_loc scnic-bile-acid-genera/between/ \
              --correl_method spearman \
              --p_adjust fdr_bh \
              --procs 2 \
              --verbose
```

> [!NOTE]
> **Question #7: Is there potential biological significance to the highly correlated genera and bile acids?**

We could continue on to attempt to create modules based on the `between` correlations, but what if we first run the same calculations again but instead of using the collapsed bile acid biom table, we used the raw bile acid concentrations? You may have noticed that not many bile acids were included on the panel and thus, observations may not need to be collapsed to reduce the number of pairwise comparisons. 

```bash
scnic between --table1 scnic-genera/modules/collapsed.biom \
              --table2 tutorial/bile-acid.biom \
              --output_loc scnic-bile-acid-genera/between-full/ \
              --correl_method spearman \
              --p_adjust fdr_bh \
              --procs 2 \
              --verbose
```

> [!NOTE]
> **Question #8: When you compare the correlations calculated between the two collapsed biom tables versus the entire raw bile acid table, which results are easier to read through? What are the pros and cons of each method? What are potential pitfalls of doing the analysis like this?**

Let's move on to generating modules based on either of the `between` methods we employed above. We'll need to use `louvain` as the module creation method instead of `naive` since `naive` doesn't work in this context (I need to find a better way to explain this). 

```bash
scnic modules --input_loc scnic-bile-acid-genera/between-full/between_spearman_correls.txt \
              --output_loc scnic-bile-acid-genera/modules \
              --min_r 0.3 \
              --method louvain \
              --verbose
```

> [!NOTE]
> **Question #9: Do you think that calculating correlations between genus-level abundances and bile acid concentrations provided additional insight into the data?**

## Next steps 
coming soon!
