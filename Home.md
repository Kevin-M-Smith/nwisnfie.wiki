### Overview
<hr>
### Installation Instructions
1. [Install and Configure Postgresql](https://github.com/Kevin-M-Smith/nwisnfie/wiki/Install-and-Configure-Postgresql)
2. [Install Dependencies](https://github.com/Kevin-M-Smith/nwisnfie/wiki/Install-Dependencies)
3. [Install R Packages](https://github.com/Kevin-M-Smith/nwisnfie/wiki/Install-R-Packages)
4. [Final Installation and Configuration](https://github.com/Kevin-M-Smith/nwisnfie/wiki/Final-Installation-and-Configuration)


<hr>
### Common Usage

<hr>
### Function Documentation
* In-session Documentation
```
# example
?RunDBDiagnostics
```
* [Documentation of Exported (Visible) Functions](https://github.com/Kevin-M-Smith/nwisnfie/raw/master/inst/etc/man/nwisnfie.pdf)
* List of Exported Functions __@TODO__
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