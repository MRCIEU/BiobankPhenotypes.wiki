### Job submission

**1)** Check the [submission sheet](https://docs.google.com/spreadsheets/d/1_yZ4Xkj34-y_t1DhPHWXNeLQlx_nc0dqRH_GWufGKQc/edit#gid=837168665) to see if your phenotype of interest has already been run  
**2)** If not, contact Chris Raistrick (chris.raistrick@bristol.ac.uk) to get added to the GWAS project on RDSF and he will make you a directory   
**3)** Add phenotype files, covariate files and scripts to input directory created above. We are providing standard covariate files, you need to either to copy these into your input directory as they are or modify as you would like. For bolt-lmm we are giving sex and chip; for plink sex, chip and the first 10 pcas.
**4)** Check permissions on the input files are set to read for all ```chmod 744 input/*```  
**5)** Email Chris and ask for your data to be copied to BC4 (as RDSF is not mounted on BlueCrystal4 we need to copy them over manually at the moment)  
**6)** Once Chris has moved the data, fill in the submission sheet with one row per phenotype, using the file names from 3). If filling in the sheet, most fields in green and orange are required, don't edit the final four red fields.

* **Name** - Your name
* **Location** - A unique name that matches that in the config file of the pipeline
* **Username** - Your University user name
* **Email** - The email address you want alerts to be sent to
* **Method** - BOLT-LMM or PLINK
* **Model** - For PLINK only (linear or logistic)
* **Phenotype name** - A unique identify for the phenotype. This will be used to create a folder for the output.
* **Phenotype description** - A description of the phenotype; how it was created, what is the aim...
* **Biobank column ID(s)** - The Biobank column IDs used to create the phenotype (optional)
* **Phenotype file** - The phenotype file containing the phenotype data (see below for details)
* **Phenotype file generation script** - The script used to generate the phenotype and covariate files
* **Phenotype column name** - The column to be used for the phenotype data
* **Covariates file** - The file to be used for the covariates data (can be the same as the phenotype file but then you must specify the covariates)
* **Categorical covariates** - The column(s) to be used for the categorical covariates (comma separated)
* **Quantitative covariates** - The column(s) to be used for the quantitative covariates (comma separated)
* **Job status** - Set to 'Hold' to hold the job back from submission, or 'Run' to run it.  
* **Job status** - Set to 'Hold' to hold the job back from submission, or 'Run' to run it.  

**7)** Check the status of the job on the sheet and wait for details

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
