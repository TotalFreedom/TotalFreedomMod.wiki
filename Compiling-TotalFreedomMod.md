**Note: This guide is not up to date for TFM 5.0.  
 An improved version is coming soon.**

### Compiling
Compiling TotalFreedomMod from source is the most reliable way to get the latest and most up-to-date version of TFM. Additionally, you can obtain versions of TFM designed for older CraftBukkit/Spigot versions.

### Preparations
In order to compile TFM, the following is required to be installed on your computer.
* [Java Development Kit 7](http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html) (JDK7) or above.
* [NetBeans 8.0.0](https://netbeans.org/downloads/) or above.

Additionally, we recommend that you install [Git SCM](https://git-scm.com/) as well. During installation, ensure that the "Make Context Menu entries" checkbox is checked.

### Setup
* Firstly, get the TFM version of choice.
  * If you have Git SCM installed (recommended), you can do this by browsing to a folder in which you'd like to store your java projects. **Note**: Git SCM makes a subfolder for you, so the folder does not have to be empty. Then open Git Bash in this folder. In Git Bash, type `git clone https://github.com/TotalFreedom/TotalFreedomMod.git`. Git will make and setup your local Git repository for you.
  * If you don't have Git SCM installed, download the appropriate source version of TFM that you'd like to install. Go to TFM's [main repository](https://github.com/TotalFreedom/TotalFreedomMod) and select the branch that you'd like to compile in the top right corner of the screen. Then click the _Download as ZIP_ button in the lower-right corner of the screen. Finally, extract that folder to a working directory. ![Download button](https://www.screenshottr.us/v/4c161d1e9dba6530a701d80200728409/29043bdca35a8f0745b27b034c6cc6a7.png)
* Download or compile the required dependencies and extract them to a new folder of choice. Make sure you download the right versions of the dependencies, as the release notes of the TFM version indicate.
  * [TF-WorldEdit](https://github.com/TotalFreedom/TF-WorldEdit) ([download](https://github.com/TotalFreedom/TF-WorldEdit/releases))
  * [TF-Essentials](https://github.com/TotalFreedom/TF-Essentials) ([download](https://github.com/TotalFreedom/TF-Essentials/releases))
  * [BukkitTelnet](https://github.com/TotalFreedom/BukkitTelnet) ([download](https://github.com/TotalFreedom/BukkitTelnet/releases))
  * [SpigotServer](http://www.spigotmc.org/)  ([BuildTools download](http://www.spigotmc.org/wiki/buildtools/))
* Open NetBeans. If you've never compiled TFM before, your Project Browser might look a bit like this:
![Project Browser](https://pravi.us/t9u)
* Right click on the top-level "TotalFreedomMod" item and click _Resolve Project Problems..._ ![Unresolved Libraries](https://www.screenshottr.us/v/302e3af963da93ceea3e232765adb338/8233b8f949fd92f0ce3ddf61594bb7eb.png)
* Click _Resolve..._
* For each unresolved library problem, do the following:
  * Click _New Library..._
  * Fill in the current exact case-sensitive TFM dependency name (`SpigotServer`, `BukkitTelnet`, `TF-WorldEdit`, and `TF-Essentials`) ![New Library](https://www.screenshottr.us/v/564dbba701fb678ad6adbcaf98fa6630/eac8ee4bab662dcf56cd4463b93d763d.png)
  * Click _Add JAR/Folder..._, browse and select the appropriate dependency name. ![Add JAR](https://pravi.us/onn)
* Click _OK_, your should now see this:
![Project problems resolved](https://www.screenshottr.us/v/3767810d7dc3f010d6f897eed6dd3ce1/3eb1fc3af3d0352487ac1c229b1eb842.png)
* Click close, your environment is now set up. If you still see errors, you might not have installed the correct dependencies or there's a version mismatch. Recheck your dependencies and try again.

### Compilation
* Compiling is as easy as clicking one of the two Hammer icons. The left icon performs a quick-compile, leaving all pre-compiled class files in tact. The right icon performs a clean-compile, and thus deletes all precompiled class files before recompiling the whole project.
* Now, TotalFreedomMod.jar should be in dist folder of your project folder.
![Project compilation](https://www.screenshottr.us/v/ef34cd94bd214e17090b5567a3d287c3/2bb34556418896b071468fd6f55271a1.png)