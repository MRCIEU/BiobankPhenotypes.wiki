### Job submission

1. Check the submission sheet to see if your phenotype of interest has already been run
2. Contact Chris Raistrick (chris.raistrick@bristol.ac.uk) to get an account created 
3. Add phenotype files, covariate files and scripts to input directory 
4. Fill in the form or edit the sheet using the file names used above
5. Check the status of the job and wait for details

### Phenotype files

https://data.broadinstitute.org/alkesgroup/BOLT-LMM/#x1-270005.2

* Space delimited text files 
* The first two columns must be FID and IID (the PLINK identifiers of an individual).
```
FID IID phenotype1 covariate1 covariate2
123456 123456 100 1 1
234567 234567 20 2 1
345678 345678 50 3 NA
```
* Any number of columns may follow.
* Columns should be separated by spaces.

### Covariate files

https://data.broadinstitute.org/alkesgroup/BOLT-LMM/#x1-280005.3

* Same format as the phenotype file described above. Can be same file.
