## VSOP26 analysis methods hands-on exercise with ADL and CutLang

In these hands-on exercises, we will look into events simulated for different physics processes and analyze their basic properties.  This task normally requires knowledge of one or more programming languages and of sophisticated analysis frameworks.  However, for these hands-on exercises, we will use a newly developed approach and setup which allows a more direct communication with data, and does not require programming or extensive knowledge of frameworks (beyond the capability of running a few commands with the [ROOT analysis framework](root.cern.ch)).  This approach is called an Analysis Description Language (ADL), and the technical setup is called CutLang.  In this approach, the analysis tasks are written with an English-like syntax in a human-readable text file, rather than being programmed into frameworks (e.g. using C++ or Python).  This text file, which we call the **ADL file**, is then automatically interpreted and run on events using the framework CutLang.  Note that event though CutLang is a framework itself, you will not need to do any programming with it, but only use it to run on events.  The only very basic programming commands would be useful when looking into and working with the results produced by CutLang, which will be given in a ROOT file.  These results will include histogrammed distributions of event quantities.  

ADL and CutLang will be briefly introduced in the beginning of the first hands-on session, but since we have very limited time, we recommend you to take a preliminary look at the [ADL website](cern.ch/adl), and in particular, check the introductory presentation at the CMS Open Data for Theorists workshop linked [here](https://indico.cern.ch/event/882586/contributions/4042626/attachments/2114837/3558059/ADL4OpenData201002.pdf).

### Exercise setup

There are two options for performing these hands-on exercises and working with CutLang:
* [Installing CutLang on your personal computer or university cluster:](#installing-cutlang-on-your-personal-computer-or-university-cluster) If you have a Unix or MacOS system and you are accustomed to working with terminals, this option is recommended. 
  * **Pros:** More flexible system where you will have more control and easier interaction with ROOT.  You will have a setup ready for future explorations. 
  * **Cons:** You will have to do the installation and compiling yourself.
* [Using binder and jupyter notebook interface:](#using-binder-and-jupyter-notebook-interface) If you have a Windows OS, or are not accustomed to working with terminals, you can proceed with this option.  
  * **Pros:** No installation required.  Only a browser window is needed.
  * **Cons:** Less flexible.  

#### Installing CutLang on your personal computer or university cluster

**1. Install ROOT**

CutLang is based on the [ROOT analysis framework](root.cern.ch).  Therefore, the first step is to install ROOT.  There are several ways of installing ROOT, which are nicely explained in https://root.cern/install/.  Please proceed with the installation choice appropriate for your OS and that is most convenient for you.  ROOT can be installed straightforwardly on linux and Mac systems.  There is also a beta release for Windows.  Since CutLang has not been tested on Windows, we recommend the [binder/jupyter](#using-binder-and-jupyter-notebook-interface) option to the Windows users. However, if you would like to familiarize yourself with ROOT, we recommend you try it!

The latest stable ROOT release is 6.22/02, however any release from 6.18 onward is acceptable.  If you already have ROOT installed for a release 6.18 or higher, you do not need to update to 6.22/02.

**2. Check flex and bison**

CutLang is a so-called runtime interpreter, which can directly read and interpret your analysis description written with the easy syntax of ADL, without the need for compilation.  In order for it to do this, CutLang relies on the tools flex and bison, which are by default included in any UNIX system.  Please check that these tools are available by

```
which flex
which bison
```
If these do not exist, please check the availability of lex and yacc:
```
which lex
which yacc
```

In the extremely unlikely case that these tools do not exist, you would need to install them.

**3. Install CutLang**

CutLang source code is hosted in https://github.com/unelg/CutLang .
To install:

```
 git clone https://github.com/unelg/CutLang.git
 cd CutLang/CLA
 make
 cd ../runs
```
This is the only time you will need to compile CutLang.  
runs directory in CutLang is where we will do all the running.

**4. Test your CutLang installation**

Make sure you are still in the `runs` directory in CutLang.
Get a sample events file:
```
wget http://opendata.atlas.cern/release/samples/MC/mc_105986.ZZ.root
```

Run CutLang using one of the basic example ADL files, e.g. `ex1.adl`:

```
./CLA.sh mc_105986.ZZ.root ATLASOD -i ex1.adl -e 10000
```

You should be seeing a table with some results and an output ROOT file called `histoOut-ex1.root`.

#### Using binder and jupyter notebook interface

Open a browser and simply click here:
https://mybinder.org/v2/gh/unelg/CutLang/master?urlpath=/lab/tree/binder%2Fexample1.ipynb

After a minute or so of waiting, a jupyter notebook `example1.pynb` will come up.  Execute the cells in the notebook.

