[PBEE](https://github.com/chavesejf/PBEE) (Protein Binding Energy Estimator) é um software desenvolvido por Elton Chaves, egresso do grupo, que utiliza o modelo machine learning baseado em descritores do Rosetta para prever a afinidade de ligação de complexos proteína - proteína.

Atualmente, o script não está destinado para paralelizarão de jobs pelo slurm, e rodará apenas em um nó

Script para utilização:
```bash
#!/bin/bash
#SBATCH --job-name=pbee             # Job name
#SBATCH --output=output.txt         # Standard output file
###SBATCH --error=error.txt         # Standard error file
#SBATCH --nodes=1                   # Number of nodes
#SBATCH --ntasks=1                  # MPI tasks (set >1 if using MPI)
#SBATCH --cpus-per-task=40          # CPUs per node
#SBATCH --mem=0                     # Memory per node

source /opt/env.d/cluster_env.sh
conda activate pbee

### User configurations ###
INPUT_DIR="/.pdb"
OUTPUT_DIR="/"
Receptor_Chain="B"
Binder_Chain="A"

### User configurations ###

if [ ! -d $OUTPUT_DIR ]
then
    mkdir -p $OUTPUT_DIR
fi

python /opt/PBEE/pbee.py \
    --ipdb "$INPUT_DIR" \
    --partner1 "$Receptor_Chain" \
    --partner2 "$Binder_Chain" \
    --odir "$OUTPUT_DIR" \

echo "Results stored in: $OUTPUT_DIR"