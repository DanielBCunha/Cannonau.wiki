```
#!/bin/bash
#SBATCH --job-name=rosetta          # Job name
#SBATCH --output=output.txt         # Standard output file
###SBATCH --error=error.txt         # Standard error file
#SBATCH --nodes=1                   # Number of nodes
#SBATCH --ntasks=1                  # MPI tasks (set >1 if using MPI)
#SBATCH --cpus-per-task=40          # CPUs per node
#SBATCH --mem=0                     # Memory per node

###=======================================================================
### Rosetta Path settings
###=======================================================================

ROSETTA3=/opt/rosetta/main/source/
ROSETTA3_DB=/opt/rosetta/main/database/
ROSETTA_TOOLS=/opt/rosetta/main/tools/


