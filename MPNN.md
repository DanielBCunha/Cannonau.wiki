[ProteinMPNN](https://github.com/dauparas/ProteinMPNN) é um software que utiliza deep learning para realizar design de sequência de proteínas.

Script para utilização:
```bash
#!/bin/bash
#SBATCH --job-name=mpnn         # Job name
#SBATCH --output=output.txt     # Standard output file
###SBATCH --error=error.txt     # Standard error file
#SBATCH --nodes=1               # Number of nodes
#SBATCH --ntasks=1              # MPI tasks (set >1 if using MPI)
#SBATCH --cpus-per-task=40      # CPUs per node
####SBATCH --mem=30G

source /opt/env.d/cluster_env.sh
conda activate mpnn

### User configurations ###
folder_with_pdbs="/"
output_dir="/"
chains_to_design="A"
sequences_per_target="1"
### User configurations ###

path_for_parsed_chains=$output_dir"/parsed_pdbs.jsonl"
path_for_assigned_chains=$output_dir"/assigned_pdbs.jsonl"
if [ ! -d $output_dir ]
then
    mkdir -p $output_dir
fi
python /opt/proteinpmnn/helper_scripts/parse_multiple_chains.py --input_path=$folder_with_pdbs --output_path=$path_for_parsed_chains
python /opt/proteinpmnn/helper_scripts/assign_fixed_chains.py --input_path=$path_for_parsed_chains --output_path=$path_for_assigned_chains --chain_list "$chains_to_design"
python /opt/proteinpmnn/protein_mpnn_run.py \
        --jsonl_path $path_for_parsed_chains \
        --chain_id_jsonl $path_for_assigned_chains \
        --out_folder $output_dir \
        --num_seq_per_target $sequences_per_target \
        --sampling_temp "0.1" \
        --seed 37 \
        --batch_size 1