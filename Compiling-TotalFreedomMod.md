### Compiling
Compiling TotalFreedomMod from source is the most reliable way to get the latest and most up-to-date version of TFM. Additionally, you can obtain versions of TFM designed for older CraftBukkit/Spigot versions.

### Preparations
In order to compile TFM, the following is required to be installed on your computer.
* [Java Development Kit 7](http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html) (JDK7) or above.
* [NetBeans 8.0.0](https://netbeans.org/downloads/) or above.
Additionally, we recommend that you install [Git SCM](https://git-scm.com/) as well. Make sure that the "Make Context Menu entries" checkbox is checked.

### Setup
* Firstly, get the TFM source version of choice.
  * If you have Git SCM installed, you can do this by browsing to a folder in which you'd like to store your java projects. **Note**: Git SCM makes a subfolder for you, so the folder does not have to be empty. Then open Git Bash in this folder. In Git Bash, type `git clone https://github.com/TotalFreedom/TotalFreedomMod.git`. Git will make and setup your local Git repository for you.
  * If you don't have Git SCM installed, download the appropriate source version of TFM that you'd like to install. Go to TFM's [main repository](https://github.com/TotalFreedom/TotalFreedomMod) and select the branch that you'd like to compile in the top right corner of the screen. Then click the "Download as ZIP" button in the lower-right corner of the screen. Finally, extract that folder to a working directory. ![Download button](https://www.screenshottr.us/v/4c161d1e9dba6530a701d80200728409/29043bdca35a8f0745b27b034c6cc6a7.png)
* Download or compile the required dependencies and extract them to a new folder of choice. Make sure you download the right versions of the dependencies, as the release notes of the TFM version indicate.
  * [TF-WorldEdit](https://github.com/TotalFreedom/TF-WorldEdit) ([download](https://github.com/TotalFreedom/TF-WorldEdit/releases))
  * [TF-Essentials](https://github.com/TotalFreedom/TF-Essentials) ([download](https://github.com/TotalFreedom/TF-Essentials/releases))
  * [BukkitTelnet](https://github.com/TotalFreedom/BukkitTelnet) ([download](https://github.com/TotalFreedom/BukkitTelnet/releases))
  * [SpigotServer](http://www.spigotmc.org/)  ([download via BuildTools](http://www.spigotmc.org/wiki/buildtools/))
* Open NetBeans. If you've never compiled TFM before, your Project Browser might look a bit like this:
![Project Browser](https://pravi.us/t9u)
* Right click on the top-level "TotalFreedomMod" item and click "Resolve Project Problems".

### Compilation
* 