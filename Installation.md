> [!CAUTION]
> SCNIC is in the process of a major version change and release (v1.0.0)! _**Please pay close attention to the version of SCNIC that you have installed and reference the appropriate documentation!!**_

# Installing `SCNIC`

## Development Version

As of November 24, 2026, the newest updates to SCNIC (and official v1.0.0 release) _**have not**_ been pushed to `bioconda`! If you would like to try out the development version of SCNIC anyways, you can install it using the instructions below. 

> [!IMPORTANT]
> Currently, this is the **only supported installation method** for SCNIC>0.6.6!!

<details>
   <summary><b>Development Version Installation Instructions</b></summary>
   <br/> 

#### 1. Clone the `dev_MA_2026` branch of the SCNIC [GitHub repo](https://github.com/lozuponelab/SCNIC/tree/dev_MA_2026)
```bash
git clone -b dev_MA_2026 --single-branch https://github.com/lozuponelab/SCNIC.git
```

#### 2. Install the SCNIC development conda environment 
Next, you'll need to install all of SCNIC's dependencies via the included [dev_env.yml](https://github.com/user-attachments/files/35384388/dev_env.yml) file . If you haven't already, move into the SCNIC directory you just cloned and download the required `dev_env.yml` file:
```bash
cd SCNIC/
```
Then, you can create the SCNIC development conda environment using the `dev_env.yml` file. Following the instructions below based on your computer's operating system:

<details>
   <summary><b>Apple Silicon Macs</b></summary>
   <br/> 

If your computer is an M-chip Mac, you'll need to set the environment subdirectory to `osx-64` since some of SCNIC's dependencies do not support the computer architecture. 
```bash
CONDA_SUBDIR=osx-64 conda env create -f dev_env.yml
```

</details>

<details>
   <summary><b>Linux, WSL, and intel Macs</b></summary>
   <br/> 

If you plan to run this tutorial on Linux, WSL, or an intel-based Mac, you don't have to worry about setting and environment subdirectory and can install it per usual. 
```bash
conda env create -f dev_env.yml
```

</details>

#### 3. Use `pip` to install SCNIC-dev and verify installation
Now that all of SCNIC's dependencies are installed into a new conda environment named `dev-scnic`, you use pip to install the development version of SCNIC. 

Activate the conda environment you just created:
```bash
conda activate dev-scnic
```

Make sure that you're still in the SCNIC directory you cloned and then run the following command:
```bash
pip install .
```

Verify the installation:
```bash
scnic --help
```

</details>


## Stable Release

SCNIC can be installed via `conda`, `mamba`, or `pixi`. Make sure that you are installing **version 1.0.0** as older versions of SCNIC on `bioconda` _**will not**_ be compatible with these docs!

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