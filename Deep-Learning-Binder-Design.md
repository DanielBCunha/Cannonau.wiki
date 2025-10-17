[Deep Learning Binder Design](https://github.com/nrbennet/dl_binder_design) é um software para geração de sequências e otimização estrutural de arquivos gerados a partir do [rfdiffusion](https://github.com/RosettaCommons/RFdiffusion)

Script para utilização:

```bash
#!/bin/bash
#SBATCH --job-name=binder_design    # Job name
#SBATCH --output=output.txt         # Standard output file
###SBATCH --error=error.txt         # Standard error file
#SBATCH --nodes=1                   # Number of nodes
#SBATCH --ntasks=1                  # MPI tasks (set >1 if using MPI)
#SBATCH --cpus-per-task=40          # CPUs per node
#SBATCH --mem=0                     # Memory per node

source /opt/env.d/cluster_env.sh
conda activate proteinmpnn_binder_design

### User configurations ###
INPUT_DIR="/scratch/daniel/test"
OUTPUT_DIR="/scratch/daniel/test"
SEQ_PER_STRUCT="1"
FAST_RELAX_CYCLES="0"
TEMP="0.3"                      #Higher temperatures mean more diversity, however too much diversity can cause unnatural structures to come up
OMITED_AA="PCM"                 #List of aminoacids ommited from end design
### User configurations ###

if [ ! -d $OUTPUT_DIR ]
then
    mkdir -p $OUTPUT_DIR
fi

python /opt/dl_binder_design/mpnn_fr/dl_interface_design.py \
    -pdbdir "$INPUT_DIR" \
    -temperature "$TEMP" \
    -seqs_per_struct "$SEQ_PER_STRUCT" \
    -relax_cycles "$FAST_RELAX_CYCLES" \
    -checkpoint_path "/opt/dl_binder_design/mpnn_fr/ProteinMPNN/soluble_model_weights/v_48_020.pt" \
    -outpdbdir "$OUTPUT_DIR/pmnn" \
    -omit_AAs "$OMITED_AA" \
    -checkpoint_name "$OUTPUT_DIR/.check.point" \

echo "Sequences made. Results stored in: $OUTPUT_DIR"

conda deactivate
conda activate af2_binder_design

python /opt/dl_binder_design/af2_initial_guess/predict.py \
    -pdbdir "$OUTPUT_DIR/pmnn" \
    -outpdbdir "$OUTPUT_DIR/.check.point/af2output"