Below are links to installing and setting up the software we will commonly use (whether you are on a PC or a Mac), along with links to useful software manuals:


### Software

#### GitHub
We use GitHub for task management and software version control. Send your GitHub username to the group member in charge of setting up the GitHub repository, so that you can be added.
If you have not used GitHub before, [join GitHub](https://github.com/join) and also either [install GitHub desktop](https://desktop.github.com/) or [install Git](https://git-scm.com/downloads) ([Git for Windows](https://git-for-windows.github.io/) here). 

Resources for learning git and GitHub workflow:
- [Primer](https://ocw.mit.edu/ans7870/6/6.005/s16/classes/05-version-control/) on version control systems and command line Git
- [Configuring](https://ocw.mit.edu/ans7870/6/6.005/s16/getting-started/#config-git) Git; Git shortcuts
- [GitHub cheat sheet](https://education.github.com/git-cheat-sheet-education.pdf)
- [10-minute GitHub guide](https://guides.github.com/activities/hello-world/)
- [Practical GitHub guide](https://stackoverflow.com/questions/315911/git-for-beginners-the-definitive-practical-guide)

#### Dropbox
Data is stored in Dropbox. You should have a paid account.

#### Latex
We write papers in latex. You will need to download [latex](https://www.latex-project.org/get/) as well as an editor (I like [texmaker](https://www.xm1math.net/texmaker/).)

#### Stata
When possible, data analysis will be done in [Stata](http://www.stata.com/). A university license may be available, or you can [order Stata directly](http://www.stata.com/order/). 
- [UNC Population Center](http://www.cpc.unc.edu/research/tools/data_analysis/statatutorial)
- [A Little Bit of Stata Programming Goes a Long Way](http://www.stata.com/meeting/11uk/baum.pdf)
- An Introduction to Modern Econometrics Using Stata, hard copy

#### Julia
We use Julia to run certain regressions faster through Stata, the command themselves are run in Stata but require installing Julia.
- You can download Julia using your computer's terminal as per this link. [Installing Julia] (https://julialang.org/install/)
- You then need to integrate Julia into Stata and download the relevant regression commands using the following code:

```
ssc install Julia
ssc install reghdfejl
```

#### Python
Python is a flexible programming language with many uses. We use it principally for structural models.
- [Install Python 2](https://www.python.org/downloads/).
- [Software Carpentry](http://swcarpentry.github.io/python-novice-inflammation/)
- [Dive into Python](http://www.diveintopython.net/)

#### Conda and version control
For projects that use Python, it's important to use a conda environment to ensure that everyone is using the same versions of software.
You will need to [download conda](https://docs.conda.io/projects/conda/en/stable/user-guide/install/index.html) which is a useful package manager.
1. Here is how to create a new environment and export it as a yml file:

```
conda create -n myenv python=3.11 // specify python versino
conda activate myenv
conda install pandas numpy scipy // install packages (you can specify version numbers)
conda env export environment.yml
```

2. Here is how to create and activate an environment from an existing yml file:
```
conda env create -f newenv.yml 
conda activate newenv
```
