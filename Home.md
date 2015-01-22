### Overview
<hr>
### Installation Instructions For Ubuntu
##### Install and Configure Postgresql
See [the official postgresql docs](http://www.postgresql.org/docs/manuals/) for details on custom installations. 

For a vanilla install, enter the following in a terminal:
```
 sudo apt-get update && apt-get install -y \
      postgresql postgresql-contrib
```

##### Install Other Dependencies

From a terminal: 
```
sudo apt-get update && apt-get install -y \
      postgresql libpq-dev libcurl4-gnutls-dev \
      libxml2-dev netcdf-bin libnetcdf-dev \
      udunits-bin libudunits2-dev r-base
```

##### Install R Packages
From a terminal, begin an R session by simply typing `R`. 
```
R
```

You should get a response similar to:
```
R version 3.0.2 (2013-09-25) -- "Frisbee Sailing"
Copyright (C) 2013 The R Foundation for Statistical Computing
Platform: x86_64-pc-linux-gnu (64-bit)

R is free software and comes with ABSOLUTELY NO WARRANTY.
You are welcome to redistribute it under certain conditions.
Type 'license()' or 'licence()' for distribution details.

  Natural language support but running in an English locale

R is a collaborative project with many contributors.
Type 'contributors()' for more information and
'citation()' on how to cite R or R packages in publications.

Type 'demo()' for some demos, 'help()' for on-line help, or
'help.start()' for an HTML browser interface to help.
Type 'q()' to quit R.
>
```

Now type after the `>` prompt type:
```
install.packages("devtools")
```

The process may begin automatically, but if your CRAN mirror is not set, then you will see something like:

```
--- Please select a CRAN mirror for use in this session ---
CRAN mirror 

  1: 0-Cloud                        2: Argentina (La Plata)       
  3: Australia (Canberra)           4: Australia (Melbourne)      
  5: Austria                        6: Belgium                    
...            
 97: USA (TN)                      98: USA (TX 1)                 
 99: USA (WA 1)                   100: USA (WA 2)                 
101: Venezuela                    102: Vietnam                    

Selection: 
```

Type the number corresponding to the selection appropriate to your locale and hit enter. When the process completes, type:

```
library(devtools)
install_github("Kevin-M-Smith/pryr")
install_github("Kevin-M-Smith/nwisnfie")
```
##### Install Files
Choose a directory where the configuration file and scripts should reside. In this example, replace `dir` with your chosen directory. From a running _R_ session, type:

```
library(nwisnfie)
InstallFiles(installDirectory=dir, overwrite = FALSE)
```


3. 
<hr>
### Common Usage

<hr>
### Function Documentation
* [Documentation of Exported (Visible) Functions](https://github.com/Kevin-M-Smith/nwisnfie/raw/master/inst/etc/man/nwisnfie.pdf)
* [Complete Function Index](https://github.com/Kevin-M-Smith/nwisnfie/wiki/Function-Index)

<hr>
### For Developers
#### Building PDF Documentation of Exported Functions

From the `nwisnfie` package directory, run:
```
rm inst/etc/man/nwisnfie.pdf
R CMD Rd2pdf . --output="inst/etc/man/nwisnfie.pdf"
```

#### Set Up a Development Environment:
   1. Install RStudio
   2. Install the `devtools` package from CRAN
   3. Clone this repository:
      `git clone https://github.com/Kevin-M-Smith/nwisnfie.git`
   4. Open the `nwisnfie.Rproj` file in the cloned directory with RStudio.