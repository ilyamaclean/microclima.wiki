`microclima` is dependant on packages that use other programming languages such as C++ and Fortran. Therefore on Windows systems, an installation of [Rtools](https://cran.r-project.org/bin/windows/Rtools/) is required prior to the installation of `microclima`.   

Check if you already have Rtools installed with the following:

`#install.packages("devtools")`

`devtools::find_rtools()`

If an installation cannot be found, then download the installer from [here](https://cran.r-project.org/bin/windows/Rtools/) ensuring that the version is compatible with your version of R. 

Run the installer, and check again with `find_rtools()` to make sure it has been installed successfully. 

