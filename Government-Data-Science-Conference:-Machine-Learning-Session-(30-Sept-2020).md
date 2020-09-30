# Chair
Annie Howard, HO ML Lead Data Scientist

## Gov.uk  - user journeys
Presenter Duncan Garmonsway, GDS & Daisy Wain, GDS (gov.uk team)

* helping people understand govt & helping government understand people
* How did your users get here?
 - almost every journey on gov.uk that is longer than 5 steps is unique. This makes it hard to answer basic questions like "what journey is the most common?"
 - Click through and bounce rates hard to interpret - eg people might have been able to do what they wanted but we don't know waht it was.
 - Google funnels don't help us interpret the complexity of what's going on.
 - Supervised learning model tried.

* Pattern and process mining
 - Aim - make it as easy as poss to start a business in the UK. 

Google analytics, use Google BigQuery to try and visualise whole journery.
Limitation of GA is you can see page some one came from, but not more of the journey - v. segmented.

* Process Mining - fuzzy miner to disregard the least frequent journey

* Pattern Mining - academic tool - Maki (spelling?) - allows search for patterns to refine behaviour. Also possible to search for behaviour between two points. Eg Maqui lets us visualise and analyse how users reach the step by step re company formation. (Alpha Gov github page)

NLP technique
doc2vec
- created a fixed lenth documentation in a vector format
-useful as a feature in downstream modelling
 - how do we make user journey data look like text data?

Conceptually
one page = 1 word
3 pages = 3 words
whole journey = 1 document

Limitation - we need to have a small number of documents than the number of words. Vocab matters. dot gov has almost as many pages as there are words in the English language

Cognitive Models
 - of web navigation.
Eg: Information foraging. How animals look for food = how people look for info. New computational models keep being built on it. nngroup.com

Cost effective pattern mining - technique
Every fortnight 10k links are changed on dot gov with a ML algorithm.

Developing dot gov user accounts to personalise the journey.

## Training weakly supervised image segmentation models by combining different types of labels
UK Hydrographic Office
Pascal Phillip   Thomas Redfern

Labels - full segmenation or sparse segmentation
I lost the plot here.

### DSTL - Machine Learning with limited data
  - Few short learning
 -Zero shot learning uses semantic descriptions in stead of labelled training data to train the model
Zero shot approaches:
 - attribute based learning;
 - ontology embedding
-semantic word embedding

Active learning
 -reduce the amount of labelling required by selecting the most informative examples
- it's a query stratey not an ML strategy.
 - can be implemented in sci kit learn

DSTL AI fest in 2 weeks - handbook......

## Optimising trade negotiations with NLP
Faisal Samin
Fruzsina Gajdos


 - draft agreement received by UK - what's the impact? have I seen this before? (policy and legal)
- turn unstructred documents into a structred dataset
 - github repo - xml -  mappingtreaties / tota

 - Text similarity algorithms
 - comp on article level
 - use cosine similarity
-put each article into vectors based on words (stemming and lemmatision made little diff - structure v. tight)
 - Tools
  - N-grams
 - Parts of speech
 - TF - IDF
 - TF - IDF + LSA
 ### Matching articles
Measures for similarity - cosine similarity, jaro winkler, levenstein
Built FTA comparison tool - enter texta and find most similar articles to enable comparion. (using cosine similarity) -rank in order of similarity
Looks very clever

FTA similarity score - can we aggregate to country?
Using supervised methods to identify non tariff trade barriers.

All analysis in R
Internal AWS powered server
Doc store software -

Polysemy is where a single word has multiple meanings.
