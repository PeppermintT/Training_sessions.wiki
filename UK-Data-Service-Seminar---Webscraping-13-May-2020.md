Webscraping

is a computational technique for capturing information stored on a web page. "Computational" is the key word, as it is possible to perform this task manually, though that carries considerable disadvantages in terms of accuracy and labour resource.

### What is the general approach for scraping data from a web page?

We begin by identifying a web page containing information we are interested in collecting. Then we need to know the following:

    * The location (i.e., web address) where the web page can be accessed. For example, the UK Data Service homepage can be accessed via https://ukdataservice.ac.uk/.
   *  The location of the information we are interested in within the structure of the web page. This involves visually inspecting a web page's underlying code using a web browser.

And do the following:

    Request the web page using its web address.
    Parse the structure of the web page so your programming language can work with its contents.
    Extract the information we are interested in.
    Write this information to a file for future use.

For any programming task, it is useful to write out the steps needed to solve the problem: we call this pseudo-code, as it is captures the main tasks and the order in which they need to be executed.