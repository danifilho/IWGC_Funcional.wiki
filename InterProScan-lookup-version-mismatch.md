# How to fix: InterProScan lookup version mismatch + Singularity mount error (HPC pipeline)

This pipeline runs InterProScan inside a Singularity/Apptainer container on an HPC cluster. Two common issues can happen after upgrading InterProScan:

1. **Lookup service version mismatch**
2. **Container mount failure** due to outdated `-B` paths (e.g., pointing to an old `data/` directory)

This guide shows how to fix both in a pipeline-friendly way.

---

## Symptoms

### A) Lookup mismatch warning (InterProScan falls back to local mode)

Typical log:

```
The version of InterProScan you are using is 5.76-107.0
The version of the lookup service you are using is 5.77-108.0
As the data in these versions is not the same, you cannot use this match lookup service.
InterProScan will now run locally
```

Meaning: the EBI lookup service is newer than your InterProScan version, so remote lookup is disabled and InterProScan runs locally.

---

### B) Singularity mount fails before the job even starts

Typical log:

```
WARNING: skipping mount of .../databases/interproscan-5.76-107.0/data: ... no such file or directory
FATAL: container creation failed: mount ... doesn't exist
```

Meaning: your pipeline still mounts an old path (e.g., `interproscan-5.76-107.0/data`) that no longer exists.

---

## Root cause

These failures usually happen when the pipeline was upgraded partially:

* The InterProScan **data directory** was updated (e.g., `databases/interproscan-5.77-108.0/data`)
* But the Snakemake/Nextflow command still references:

  * an old `data/` path (mount error), and/or
  * an old container (lookup mismatch)

To fix it, **keep container version and data version aligned**.

---

## Fix (recommended): upgrade InterProScan container and data to the same release

### 1) Download InterProScan data for the desired version

Example for `5.77-108.0` (adjust paths to your project layout):

```bash
cd /path/to/project
mkdir -p databases
cd databases

# download + extract data
wget https://ftp.ebi.ac.uk/pub/software/unix/iprscan/5/5.77-108.0/interproscan-5.77-108.0-64-bit.tar.gz
wget https://ftp.ebi.ac.uk/pub/software/unix/iprscan/5/5.77-108.0/interproscan-5.77-108.0-64-bit.tar.gz.md5
md5sum -c interproscan-5.77-108.0-64-bit.tar.gz.md5
tar -pxvzf interproscan-5.77-108.0-64-bit.tar.gz

# the extracted folder should contain `data/`
ls -lh interproscan-5.77-108.0/data
```

> Note: InterProScan data is large. Make sure you have enough disk space.

---

### 2) Pull the matching Singularity image

The official documentation provides a container image for each InterProScan version. Use the same version tag:

```bash
cd /path/to/project/images
singularity pull interproscan_5.77-108.0.sif docker://interpro/interproscan:5.77-108.0
```

This ensures the InterProScan executable inside the container matches the data version you downloaded.

---

### 3) Update the pipeline bind mounts

Your InterProScan command should mount:

* the **data directory** to `/opt/interproscan/data`
* the project working directory to `/data`
* a local temp directory to `/interproscan_temp`



