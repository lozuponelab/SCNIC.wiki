# Basic SCNIC Tutorial

this should be loosely based on the (new) `q2-SCNIC` tutorial for consistency purposes!

**madis to-dos:**

- [ ] basic install instructions (link out to full install instructions for further info)
- [ ] add hyperlinks to gut-to-soil files needed for tutorial - tell them to download these
- [ ] go through `scnic within`
- [ ] go through `scnic between` - NEED TO FIGURE OUT HOW TO PUT THIS IN THE TUTORIAL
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

## `within` correlation calculations

## `between` correlation calculations

## module assembly 

## Next steps 
