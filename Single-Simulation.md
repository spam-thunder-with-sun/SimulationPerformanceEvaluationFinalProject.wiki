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

The **header.txt** and **data.txt** files, containing respectively the parameters' setting and the corresponding data points, is the simulation output, analyzed by the **outputAnalysis.m** main Matlab file, with the following ordered list of function calls:


1. compareExpGrowths.m
2. plotLogSForCurve.m
3. phasePlot.m
4. compareLogGrowths.m
5. plotLogSimulation.m
6. plotLogIteration.m
7. compareMeansModels.m
   * isInCI.m
   * plotBarCI.m
8. compareLogFittedGrowths.m
9. gillespie.m
   * Compute_Multiple_Simulations()
   * seed.m
   * Execute_Gillespie_Algorithm()
10. compareResiduals.m
11. compareGillespieResiduals.m

### C. Single simulation output analysis

Supplementary table 2 and 3, referring to footnote 8:

> 95% confidence intervals for each $\mu(N_i)$ and $\sigma^2(N_i)$ are given in Supplementary Table 2 and 3, and they were computed with the Bootstrap method.

[SupplementaryTable2.csv](https://github.com/user-attachments/files/16106856/SupplementaryTable2.csv)

[SupplementaryTable3.csv](https://github.com/user-attachments/files/16106857/SupplementaryTable3.csv)

