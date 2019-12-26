## Search Functions

The algorithm uses separate search functions for each of the pre-defined keywords. (Note that this is not ideal and will be changed in a future release).


Each of these search functions look for a specific keyword in the text recognized by the OCR engine. Upon finding the keyword, the function searches for the specific regular expression associated with the keyword. This expression is obtained by examining actual field samples manually.


The search functions returns this regular expression as the search result. 


This system has known problems. These include missing out on data, faulty formatting (formatting will be removed in a future release), etc.
