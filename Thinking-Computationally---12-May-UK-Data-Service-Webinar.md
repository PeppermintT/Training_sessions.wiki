# Notes from UK Data Service Seminar - Thinking Computationally 12 May 2020

I was really interested in this because of the emphasis on documenting workflow. Presenters worked in a Jupyter Notebook environment and walked through the Big 5 topics.

*  1.Thinking computationally
*  2.Writing code
*  3.Computational environments
*  4.Manipulating structured and unstructured data
*  5. Reproducibility of the scientific workflow

The Jupyter Notebooks are found https://github.com/UKDataServiceOpen/comp-soc-sci/tree/master/code

## Concepts/Points of interest:

* The concept of literate programming. Literate programming is an approach that emphasises the readability and fluency of code. The father of this approach, Donald Knuth (1984, p. 97), summarised its high level aim:

Let us change our traditional attitude to the construction of programs: Instead of imagining that our main task is to instruct a computer what to do, let us concentrate rather on explaining to human beings what we want a computer to do.

Basically we need to be mindful that humans need to read the code to improve it and work with it! Not just computers!

* Webscraping Example - from Australian charity commission website. Nice functional code. Need to come back to this and use as a starting point and learn from it.

* Useful section on Computational Environment. Computational environments tend to be unique: for example, you may have different software applications installed on your machine compared to a colleage; or some machines in your computer lab run Windows 10, others Windows 7. This customisability presents considerable challenges for conducting, sharing and reproducing scientific work. In the words of the Turing Institute:[5]

The analysis should be mobile. Mobility of computing environment is defined as the ability to define, create, and maintain a workflow locally while remaining confident that the workflow can be executed elsewhere.

Key takeaway: we need to capture the computational environment. 
There are different methods for doing this. 
The Turing Institute has set out different methods along with pros and cons. https://the-turing-way.netlify.app/reproducible_environments/reproducible_environments.html

Notebook 5 contains code on JSON formats. J
SON files result from webscaping. Will need to come back to this as haven't worked with JSON formats much before.

## Key points for documenting your workflow:

a)Tell us about your software 
b) Tell us about your data 
c) Show us how you prepped/processed your data 
d) Show the analysis 
e) Save the work openly.

