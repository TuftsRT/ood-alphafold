# AlphaFold Open OnDemand App

This repository contains an Open OnDemand Batch Connect app for running
[AlphaFold 2](https://github.com/google-deepmind/alphafold) protein structure
prediction as a batch job on the Tufts HPC Slurm cluster.

The app does not provide an interactive interface. It submits the AlphaFold
pipeline as a job, and the session card links to the working directory where
the results are written.

## Features

- Supports AlphaFold versions `2.3.1` and `2.3.2` (loaded as
  `alphafold/<version>` modules).
- Takes input either as one or more FASTA files (`fasta_paths`), or as up to
  10 amino acid sequences typed into the form. Each sequence is written to
  `sequence_<n>.fasta` in the working directory.
- Supports both `monomer` and `multimer` model presets.
- Advanced options: `models_to_relax` (2.3.2+), `run_relax` (2.3.1 only),
  `use_precomputed_msas`, `num_multimer_predictions_per_model`, and free-form
  extra parameters.
- Turns on GPU relaxation (`--use_gpu_relax`) automatically when the job lands
  on a GPU node.
- Finds Slurm partitions, GPU types, CPU, memory, and wall-time limits when
  the form loads, through a shared resource-discovery partial.
- Optional "Request priority start" checkbox that submits with
  `--qos=interactive` and limits the resource fields to that QOS.

## Repository Layout

- `manifest.yml`: Open OnDemand app metadata.
- `form.yml.erb`: Launch form.
- `form.js`: Symlink to the shared site form logic at
  `/etc/ood/config/apps/dashboard/batch_connect/partials/form.js`.
- `submit.yml.erb`: Slurm submission template (time, CPUs, memory, partition,
  GPU `gres`/constraint, and QOS).
- `template/before.sh.erb`: Session metadata and working-path setup.
- `template/script.sh.erb`: Main AlphaFold launcher.
- `view.html.erb`: Session card with a link to the output directory.

## Requirements

- Open OnDemand with Batch Connect support.
- Slurm scheduler.
- `alphafold/2.3.1` and/or `alphafold/2.3.2` modules on compute nodes that
  provide `run_alphafold.sh`.
- AlphaFold databases and flag files at
  `/cluster/tufts/biocontainers/datasets/alphafold`, named
  `<database>_monomer.ff` and `<database>_multimer.ff`
  (for example `full_db_20231031_monomer.ff`).
- The shared site partials:
  - `/etc/ood/config/apps/dashboard/batch_connect/partials/form.js`
  - `/etc/ood/config/apps/dashboard/batch_connect/partials/resource_discovery.erb`
  - `/etc/ood/config/apps/dashboard/batch_connect/partials/partition_qos.rb`

## Usage

1. Choose a partition, wall time, cores, memory, and (optionally) a GPU type.
2. Choose the AlphaFold version and database.
3. Set the **Working directory** and an **Output directory name** (relative
   to the working directory).
4. Provide input, either:
   - **fasta_paths**: one or more FASTA files, separated by commas, or
   - **Input protein sequences**: check the box and paste up to 10 sequences.

   If `fasta_paths` is set, it takes priority over the typed sequences.
5. Choose `monomer` or `multimer` and set `max_template_date`
   (default `2020-01-01`).
6. Optionally open **Advanced Options** for relaxation, precomputed MSAs,
   multimer predictions per model, or extra flags.
7. Launch. When the job is running, use the session card link to browse the
   output.

## Site-Specific Configuration

These values are hardcoded for Tufts and need to be changed for another site:

- `form.yml.erb`: `cluster: "pax"`, the paths to the partials, the version
  and database lists, and the `/cluster/tufts` and `/cluster/home` path-selector
  favorites.
- `template/script.sh.erb`: `database_path` and the `alphafold/<version>`
  module name.
- `submit.yml.erb`: the email address domain (`@tufts.edu`) and the
  `partition_qos.rb` path.

## Troubleshooting

- **Job fails right away**: check that the selected `alphafold/<version>`
  module loads on the compute node and that the database flag file exists.
- **Typed sequences are not used**: clear the `fasta_paths` field, because it
  takes priority over the typed sequences.
- **Relaxation options seem to do nothing**: `run_relax` only applies to
  2.3.1, and `models_to_relax` only applies to 2.3.2 and later.
- **Running on CPU only**: AlphaFold still runs but is much slower. Choose a
  GPU type for realistic run times.

## Upstream References

- [AlphaFold repository](https://github.com/google-deepmind/alphafold)
- [AlphaFold flags and usage](https://github.com/google-deepmind/alphafold#running-alphafold)
- [Tufts HPC](https://it.tufts.edu/high-performance-computing)
