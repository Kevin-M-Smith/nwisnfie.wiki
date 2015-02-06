#### Install Files
Choose a directory where the configuration file and scripts should reside. In this example, replace `dir` with your chosen directory. From a running _R_ session, type:

```
library(nwisnfie)
InstallFiles(installDirectory=dir, overwrite = FALSE)
```

#### Windows
Backward slashes in path must be _escaped_ with '\'. (e.g. ```path\\to\\dir```)