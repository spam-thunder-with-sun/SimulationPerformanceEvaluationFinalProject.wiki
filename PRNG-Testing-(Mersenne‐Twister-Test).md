To perform the test and obtain reproducible results, run the **MersenneTwistertest.csproj** file, after setting the input parameters accordingly.

### Program.cs

```
static int NSEED = 100;
static int NSAMPLE = 100000;
```

A **data.txt** file, containing the sequential prime number seeds on the first row and the corresponding data points for each iteration in the following rows, is the output test, analyzed by the **PRNG_test.m** main Matlab file, with the auxiliary function *plotAll.m*.


> [!NOTE]  
> The output test is too large and cannot be uploaded to Github. After running the C# project file, the output file should appear inside the folder within a few minutes (it can be more, based on your operating system). Then, you can run the main Matlab file to perform the associated statistical analysis.


