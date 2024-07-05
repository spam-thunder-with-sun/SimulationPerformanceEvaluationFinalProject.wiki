To perform the simulation and obtain reproducible results, run the **LogisticSimulation.csproj** file, after setting the input parameters accordingly.

### Program.cs
```
const int START_POPULATION = 51;
const double CROWDING_COEFFICIENT = 0.00001;
const double REPRODUCTION_PROBABILITY = 0.1;
const double DEATH_PROBABILITY = 0.05;
static int NSIMULATIONS = 1000;
static int ITERATIONS = 500;
```

The **header.txt** and **data.txt** files, containing respectively the parameters' setting and the corresponding data points, is the simulation output, analyzed by the **outputAnalysis.m** main Matlab file.

### C. Single simulation output analysis
