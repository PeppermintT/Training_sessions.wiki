Link to (free) course: https://www.udemy.com/course/reproducible-analytical-pipelines/learn/lecture/8778586#overview

# Section 1 Key Points

* RAP is about ensuring analysis is reproducible and transparent.
* There is lots of emphasis on using open source tools. (Rstudio, R, Rtools (required to build packages), git (command line or GUI - this is extremely important), github (need to be able to push and pull to/from a remote repository))
* Also  this is about using Data Ops best practice for producing statistical/data reports. Essentially this is about converting data into a data product in a clear, simple way that is replicable and transparent.
* The method is language agnostic - python or R (or something else) is fine.
* This is also about bringing method and structure to version control (Git is the tool for version control; Github is the web based tool for git version control.
* The RAP companion https://ukgovdatascience.github.io/rap_companion/ is the source to look at to get a sense of the tools I need to get familiar with (eg Git and GitHub) in order to be able to work more effectively.

* To persuade other that RAP is worthwhile you may need to develop a business case. Here’s a gov.uk example for a different scenario, the principles still apply https://www.gov.uk/government/publications/libraries-alternative-delivery-models-toolkit/stage-6-business-case

* Code reviews and transparent coding is important. RAP buddy a good idea.

Other great sources:
* https://software-carpentry.org/lessons/
* Great overview of RAP from public health scotland
https://www.isdscotland.org/About-ISD/Methodologies/_docs/Reproducible_Analytical_Pipelines_paper_v1.4.pdf

# Section 2 Choose Your RAP Battle Wisely

* Core principle is do not repeat yourself. If you find yourself doing repeatable tasks (eg cut and paste) this is RAPable.
* In terms of the inputs we are aiming for minimal tidy data.
 "Tidydatasets provide a standardized way to link the structure of a dataset (its physical layout)with its semantics (its meaning). 
