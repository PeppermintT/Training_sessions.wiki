Reflecting

Implemeting the simple example was very straightforward. Basically the steps are:

1) Import relevant python modules
2) Request webpage contents ( request module)
3) Parse the webpage (beautiful soup)
4) Extract the information 
5) Write this file for future use and save it (pandas)

When working through the more complex charity example the trickiest thing was finding the html tags relating to the content that I was most interested in. Basically once we have parsed we:
a)determine whether the tags are unique or not - this determined a find() or findall().
b) If findall() we need to identify the relevant section using a search term to extract the relevant content between
the  <span></span>  tags.
c) We then convert it into a dataframe using pandas.

Both webpage examples were static webpages. There are dynamic webpages - in such a case you may be able bypass the webpage and access the databased behind it. (Example given was teh ROI charity commission). This may require a python module called Selenium that mimics the launching of a browser. (Don't really get this yet).