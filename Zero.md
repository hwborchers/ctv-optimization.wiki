# Diary for the Optimization Task View

## 2018

*2018-03-02* New Version of the OTV

- Added package *nlsr* and noted *nlmrt* as being now-deprecated.
- Introduced anchors for all sections and subsections.

*2018-02-22* New Version of the OTV

Added the following (mostly new) packages to the task view:
- lsei -- Solving Least Squares or Quadratic Programming Problems under Equality/Inequality Constraints
- Dykstra -- Quadratic Programming using Cyclic Projections
- rosqp -- Quadratic Programming Solver using the 'OSQP' Library
- mlrMBO -- A Toolbox for Model-Based Optimization of Expensive Black-Box Functions
- RcppNumerical -- 'Rcpp' Integration for Numerical Computing Libraries
- hydromad -- Hydrological Model Assessment and Development

*2018-01-26*

Removed the link to "Comparison of some heuristic optimization methods" from the year 2012.

## 2017

*2017-11-28* New version of the OTV

* Added CVXR to the 'infrastructure' section, copying the description and adding a hint to CVX.
* Shortened the corresponding entries for 'optimx' and 'ROI'. 
  Actually, 'optimx' has been replaced by 'optimr' (and 'optimrx').
* The packages 'Rcgmin' and 'Rvmmin' have been moved to the "General Purpose Solvers" section;
  package 'Rtnmin' (which was not mentioned before) has been added there.

*2017-11-20* Balasubramanian Narasimhan: **CVXR now on CRAN** (e-mail to me)

> It's been a while and I am happy to report that the CVXR project has now come to fruition and is now on CRAN.  
  (Binaries for Windows and Macs will appears on CRAN's schedule, of course.)  
  We also have a number of examples at https://cvxr.rbind.io  
  Also forgot to mention our paper:  
  https://web.stanford.edu/~boyd/papers/cvxr_paper.html

*2017-11-16* A new version of the OTV has been sent to CRAN;  

* Achim Zeileis found a small, but irritating fault and corrected it himself.
* The OTV has its own repository now on Github.  
  Of course, the official Internet host will be CRAN, all changes have to be transferred to CRAN.

## To Do List

* To be considered: *optimization*
* To be recategorized: *copulaedas*

* Remove "Comparison of some heuristic optimization methods" from the Related Links as it is too old (2012) and not really valid anymore.

* Check package *ucminf* for unfortunate instabilities in the 'maxstep' option;
  if necessary, discuss with the package maintainer.

Packages on GitHub only:
- [rcbc](https://github.com/dirkschumacher/rcbc)
- [taoR](https://github.com/jtilly/taoR)


## Possible Tasks for a Task View Maintainer

Here is a list of activities I have done during the last three years while editing and maintaining the Optimization Task View (OTV) in sole responsibility. Not all of then are truly required for maintenance.

- answering inquiries and suggestions on the task view mailing list; that can
  mean discussions why a package is not in OTV, or maybe why it should included
  in another TV;

- once a month scan on CRAN the list of new or renewed packages;

- if a new package is to be included with the OTV, shortly check documentation
  and examples, if necessary contact the author to clarify things or propose
  changes (authors are mostly happy when being contacted for their packages);

- Once every six months, search Github for new R optimization packages, and
  if necessary, contact the authors why these are not not on CRAN (support them
  in their interaction with CRAN administrators);

- rethink the structure and classification of the task view once a year;
  reorganization can be very time-consuming; check package classification
  according to AMS (this is actually overdue);

- stay in contact with other R developers of optimization packages throughout
  the year, giving and receiving infos about new trends;

- from time to time check optimization facilities in other systems like Python,
  Julia, SciLua, or MATLAB (esp. Julia is a valuable resource);

- the most important new aspect during the last years: convex optimization -- 
  requiring the maintainer to dig deeper into this exciting field.

- answer requests for reviews for the R-Journal or the Journal for statistical
  software; at least know who could be contacted to act as reviewer.

- etc. (I may have forgotten some smaller tasks, like interacting with Achim
  Zeileis, if there is a syntax error in your new version of the task view.)