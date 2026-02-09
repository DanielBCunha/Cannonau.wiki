[MAFFT](https://mafft.cbrc.jp/alignment/server/index.html) é um software de alinhamento de sequências de aminoácidos e nucleotídeos.

Script para utilização:
```
#!/bin/bash
#SBATCH --job-name=pbee             # Job name
#SBATCH --output=output.txt         # Standard output file
###SBATCH --error=error.txt         # Standard error file
#SBATCH --nodes=1                   # Number of nodes
#SBATCH --ntasks=1                  # MPI tasks (set >1 if using MPI)
#SBATCH --cpus-per-task=40          # CPUs per node
#SBATCH --mem=0                     # Memory per node

source /opt/env.d/cluster_env.sh
conda activate /opt/mafft

### User configurations ###
INPUT="/.fasta"
OUTPUT="output_directory/.fasta"

### Create output directory, if it doesn't exist ###
if [ ! -d $OUTPUT_DIR ]
then
    mkdir -p $OUTPUT_DIR
fi

### Main script ###
mafft $INPUT > $OUTPUT
