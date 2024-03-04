## Installing Semblans

There are two ways to install Semblans. The easiest way is to download the pre-built binaries [here](https://github.com/gladshire/Semblans/releases/tag/v1.0.0).

Otherwise, if the user wishes build it from source, they can follow these steps:

Clone the Semblans repository into whichever directory you would like to store it:
```
git clone https://github.com/gladshire/Semblans.git
```
Once cloned, navigate into the Semblans root directory and execute its installation script. It is important to run the script while in its directory. Please allow several minutes for installation.
**install.sh**:
```
./install.sh
```
NOTE: Semblans can perform annotation on assembled transcripts and uses the PANTHER functional protein database. However, by default Semblans will not download the database due to its size (~70Gb). Therefore, **if the user wishes to perform annotation, they must include the ```--with-panther``` or ```-p``` flag when calling ```install.sh```, like so:**
```
./install.sh --with-panther
```
or
```
./install.sh -p
```
Semblans is designed to be simple to install and completely self-contained. Therefore, Semblans will automatically install all external libraries, dependencies, and datasets within its root directory to avoid any package conflicts. Once installed, these third-party tools can be found in the **external** directory.