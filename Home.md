<h1 align="center">SGSSI Wiki</h1>
<div align="center">
  <img width="200" src="https://github.com/Botxan/SGSSI/assets/33251573/2c0fc8d3-f14e-453d-a81f-311fc6e78835">
  <p align="center"><i>Simple manuals of use of the programs included in the repository code.</i></p>
</div>

Navigate through the sidebar

# Compile
Each of the programs is included in a directory along with a `compile.sh` file. You can run the latter to compile the program in the current directory.

# Parallel programs
Some programs have been developed to run in parallel with OpenMP. To set the number of threads to use, the environment variable OMP_NUM_THREADS must be changed:
```
export OMP_NUM_THREADS=<number of threads>
```