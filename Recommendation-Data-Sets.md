## Collections

* [Recommendation and Ratings Public Data Sets (Github Gist)](https://gist.github.com/entaroadun/1653794)
* [Datasets for Investigating Recommender Systems (KDnuggets)](http://www.kdnuggets.com/2016/02/nine-datasets-investigating-recommender-systems.html)

## Scholarly Paper Recommendation Datasets

[http://www.comp.nus.edu.sg/~sugiyama/SchPaperRecData.html](http://www.comp.nus.edu.sg/~sugiyama/SchPaperRecData.html)

#### Dataset 1 (small dataset)
* Candidate papers to recommend (597 papers published in ACL'00 to '06 main conference) constructed from ACL Anthology Reference Corpus (ACL ARC)
* 15 junior and 13 senior researchers' interests

#### Dataset 2 (large dataset)
* Candidate papers to recommend (100,531 papers published in various kinds of proceedings '00 to '10) constructed from ACM Digital Library (ACM DL)
* 50 researchers' interests

## Book-Crossing Dataset
[http://www2.informatik.uni-freiburg.de/~cziegler/BX/](http://www2.informatik.uni-freiburg.de/~cziegler/BX/)

#### BX-Users
* Contains the users. Note that user IDs (`User-ID`) have been anonymized and map to integers. Demographic data is provided (`Location`, `Age`) if available. Otherwise, these fields contain NULL-values.

#### BX-Books
* Books are identified by their respective ISBN. Invalid ISBNs have already been removed from the dataset. Moreover, some content-based information is given (`Book-Title`, `Book-Author`, `Year-Of-Publication`, `Publisher`), obtained from Amazon Web Services. Note that in case of several authors, only the first is provided. URLs linking to cover images are also given, appearing in three different flavours (`Image-URL-S`, `Image-URL-M`, `Image-URL-L`), i.e., small, medium, large. These URLs point to the Amazon web site.

#### BX-Book-Ratings
* Contains the book rating information. Ratings (`Book-Rating`) are either explicit, expressed on a scale from 1-10 (higher values denoting higher appreciation), or implicit, expressed by 0.

## Yahoo News Feed dataset

[http://webscope.sandbox.yahoo.com/catalog.php?datatype=r](http://webscope.sandbox.yahoo.com/catalog.php?datatype=r)

#### R10 - Yahoo News Feed dataset, version 1.0 (1.5TB)

* The Yahoo News Feed dataset is a collection based on a sample of anonymized user interactions on the news feeds of several Yahoo properties, including the Yahoo homepage, Yahoo News, Yahoo Sports, Yahoo Finance, Yahoo Movies, and Yahoo Real Estate. The dataset stands at a massive ~110B lines (1.5TB bzipped) of user-news item interaction data, collected by recording the user- news item interaction of about 20M users from February 2015 to May 2015. In addition to the interaction data, we are providing the demographic information (age segment and gender) and the city in which the user is based for a subset of the anonymized users. On the item side, we are releasing the title, summary, and key-phrases of the pertinent news article. The interaction data is timestamped with the user’s local time and also contains partial information of the device on which the user accessed the news feeds, which allows for interesting work in contextual recommendation and temporal data mining.
* The dataset may be used by researchers to validate recommender systems, collaborative filtering methods, context-aware learning, large-scale learning algorithms, transfer learning, user behavior modeling, content enrichment and unsupervised learning methods.

## Stumbleupon

[https://www.kaggle.com/c/stumbleupon](https://www.kaggle.com/c/stumbleupon)

* **train.tsv**  is the training set and contains 7,395 urls. Binary evergreen labels (either evergreen (1) or non-evergreen (0)) are provided for this set.
* **test.tsv** is the test/evaluation set and contains 3,171 urls.
* **raw_content.zip**, a zip file containing the raw content for each url, as seen by StumbleUpon's crawler. Each url's raw content is stored in a tab-delimited text file, named with the urlid as indicated in train.tsv and test.tsv.