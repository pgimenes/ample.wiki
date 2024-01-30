## Getting Started - MSc Projects

Follow these instructions if you are an Imperial College student working on AGILE as part of your MSc or MEng project.

1. Start by cloning the repository. 

```bash
git clone https://github.com/pgimenes/agile.git
```

2. Add the contents of `utilities.sh` to your bashrc.
```bash
cd agile
cat scripts/utilities.sh >> ~/.bashrc
```

3. In a new terminal, setup the required Vivado version (2019.2).
```bash
setup_vivado 19.2
```

3. If you don't have `conda` installed yet, download the installation file for your platform from the [link](https://www.anaconda.com/download#downloads) and execute with all default settings. For example:
```bash
wget https://repo.anaconda.com/archive/Anaconda3-2023.09-0-Linux-x86_64.sh
chmod +x Anaconda3-2023.09-0-Linux-x86_64.sh
./Anaconda3-2023.09-0-Linux-x86_64.sh -b
``` 

4. Create a conda environment from the defined yaml file and install pip dependencies.
```bash
conda env create -f environment.yml
conda activate agile
pip install -r $WORKAREA/requirements.txt
```

> Note: a common error is that conda does not update the path to use the environment version of python and pip. Check this by running `which pip` and ensuring this points to a path within your anaconda installation.

5. Run the build script to update submodules, build register banks and the Vivado build project.

```bash
source $WORKAREA/scripts/build.sh
```

6. Generate the simulation payloads. For example, for the KarateClub dataset:

```bash
$WORKAREA/scripts/initialize.py --karate --gcn --payloads --random
```

7. Build the testbench.
```bash
cd $WORKAREA/hw/sim
make build
```

8. Run the simulation.
```bash
make sim GUI=1
```