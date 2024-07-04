## Parameter Tuning

To perform the tuning and obtain reproducible results, run the **LogisticSimulation.csproj** file, after setting the input parameters accordingly.

### Program.cs

Initial population $N_0$ range setting:

```
const int START_START_POPULATION = 1;
const int END_START_POPULATION = 51;
const int STEP_START_POPULATION = 2;
```

Crowding coefficient $c$ range setting:
```
const decimal START_CROWDING_COEFFICIENT = 0.00001M;
const decimal END_CROWDING_COEFFICIENT = 0.0001M;
const decimal STEP_CROWDING_COEFFICIENT = 0.00001M;
```
Reproduction probability $R$ (and Death probability $D$) range setting:
```
const decimal START_REPRODUCTION_PROBABILITY = 0.05M;
const decimal END_REPRODUCTION_PROBABILITY = 1M;
const decimal STEP_REPRODUCTION_PROBABILITY = 0.05M;
```
General settings, including discrete growth rate ($r$) equal to $R-D$:
```
static int NSIMULATIONS = 100;  
static int ITERATIONS = 500;
static decimal R_D = 0.05M;
```

A **data.txt** file, containing the parameters' setting on the first 9 rows and the corresponding data points (4 parameters + 500 iteration means) for each setting (row) in the following rows, is the output test, analyzed by the **tuning.m** main Matlab file.

[SupplementaryTable1.csv](https://github.com/user-attachments/files/16100984/SupplementaryTable1.csv)
