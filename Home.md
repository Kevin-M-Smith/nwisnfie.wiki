### Overview
<hr>
### Installation Instructions
#### Ubuntu Installation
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

2. Fire Up _R_
From a terminal:
```

```
<hr>
### Common Usage

<hr>
### Function Documentation
* [Exported Functions PDF](https://github.com/Kevin-M-Smith/nwisnfie/raw/master/inst/etc/man/nwisnfie.pdf)
* [Complete Function Index](https://github.com/Kevin-M-Smith/nwisnfie/wiki/Function-Index)

<hr>
### For Developers
* Building Exported Functions PDF
From the `nwisnfie` package directory, run:
```
rm inst/etc/man/nwisnfie.pdf
R CMD Rd2pdf . --output="inst/etc/man/nwisnfie.pdf"
```