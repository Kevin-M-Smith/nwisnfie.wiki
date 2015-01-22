### Overview
<hr>
### Installation Instructions For Ubuntu
1. [Install and Configure Postgresql](https://github.com/Kevin-M-Smith/nwisnfie/wiki/Install-and-Configure-Postgresql)
2. [Install Dependencies](https://github.com/Kevin-M-Smith/nwisnfie/wiki/Install-Dependencies)
3. [Install R Packages](https://github.com/Kevin-M-Smith/nwisnfie/wiki/Install-R-Packages)
4. [Install and Configure `nwisnfie`]

##### Install Files
Choose a directory where the configuration file and scripts should reside. In this example, replace `dir` with your chosen directory. From a running _R_ session, type:

```
library(nwisnfie)
InstallFiles(installDirectory=dir, overwrite = FALSE)
```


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