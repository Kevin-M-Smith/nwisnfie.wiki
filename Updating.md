To update, the `nwisnfie` package must first be uninstalled. In an _R_ session, enter the following:

```
detach("package:nwisnfie", unload=TRUE)
remove.packages("nwisnfie")
```

To install the latest version of `nwisnfie`:
```
library(devtools)
install_github("Kevin-M-Smith/nwisnfie")
library(nwisnfie)
```