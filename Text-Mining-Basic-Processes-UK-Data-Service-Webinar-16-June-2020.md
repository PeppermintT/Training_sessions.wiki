This follows on from the 2 June 2020 webinar.

# Recap
There are four basic steps relating to text mining:
* retrieval
* processing
* extraction
* analysis
This webinar focussed on processing and extraction.

# Processing - this step relates to turning raw data into useful data.

## a) Tokenization
Tokens are the lowest unit for Natural Language Processing analysis.  A token can be an entire document, a paragraph, a sentence or a word. You will need to determine your token and that will depend on your research question and your subject matter. Note that when you tokenize by word, punctuation counts as a word.

## b) Standardisation
This goal for this stage of the processing is to ensure that language is consistent. This relates to acronyms and abbrevations. For examples are " km/h", "km per hour", and " kilometers per hour" used interchangably? If so you will want to standardise. Basically you can't really do this without knowing your data. Another example relates to capitalisation of words.

* A good way of standardising is to use Regular Expressions. (Neat python dictionary example in the slides).

## c) Removing irrelvancies
* Punctuation is it's own token when you tokenize at word level. You may want to remove full stops and commas.
* Stop words are common words (and, the etc) and can be removed without losing meaning/gist of text.

## d) Consolidation
This stage is about getting the highest linguistic form  of the same word. Broadly two methods:
* Stemming - the more aggressive of the two options with regard to editing endings. Stemming can make it hard to tell the difference between a noun and a verb.
* Lemmatization - deplurarises nouns; takes the verb to the root. Nouns and verbs are kept seperate.

## Part of Speech Tagging 
This is an intermediate step of processing where words are given their part of speech (eg pronoun, verb, noun etc)

## Chunking
This is an NLP process that recognises that words belong to the same sentence.

##Named Entity Recognition
This process aims to group words to similar entities. (This won't be 100%; be prepared to train NER process with your data!)

# Processing Order
The stages have been set out like they are linear. In reality the order will be, in part, determined by the research question. For example:
* Chunking and/or Part of Speech tagging requires that the text is already tokenized.
* It may be best to standardise acronyms before changing uppercase.
* When you do change the process flow, ensure you run the whole thing from scratch. Replicability matters.

## Extraction - word frequency
eg: used for customer reviews

## Extraction  - word similarity
Concept of word vectors introduced. (Python spaCY package). Each word has a vector of 300 dimensions depending on how words are used. 
Colocation - what words typically come before and after.

## Extraction - document similarity
* this is very sensitive to how documents are processed
* this is about building a vector for documents and comparing them. Returns 0 to 1, where 1 is identical.

## Extraction - discovery

This was about capturing a pattern to discover context and use. I got a bit confused.

