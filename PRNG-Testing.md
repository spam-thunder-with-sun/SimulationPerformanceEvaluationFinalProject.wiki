## Mersenne-Twister Test

To perform the test and obtain reproducible results, run the **MersenneTwistertest.csproj** file, after setting the input parameters accordingly.

### Program.cs

```
static int NSEED = 100;
static int NSAMPLE = 100000;
```

A **data.txt** file, containing the sequential prime number seeds on the first row and the corresponding data points for each iteration in the following rows, is the output test, analyzed by the **PRNG_test.m** Matlab file.

> [!NOTE]  
> The output test is too large and cannot be uploaded to Github.


