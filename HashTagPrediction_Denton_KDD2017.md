[Link to paper (PDF)](http://www.thespermwhale.com/jaseweston/papers/imagetags.pdf)

I was looking to see if there was a zero-shot learning method that's suitable for reading instagram hashtags and predicting (or help predicting) objects in an image. But I got this instead. It uses user specific info(age, gender, country, home city), and image features to predict hashtags for unseen photos. It uses an embedding model, but then they just try bunch of different networks. Precision/Recall is their evaluation method as it's most common in prediction tasks. 

It's not that interesting of a paper, but the dataset and the hashtag dist'n part is something LG project people can take a look at. (Since we have to crawl N.American data now...) 

It's also interesting to see how they've included age, gender, location as features, then a year later this paper was published [Netflix thinks these features have close to zero prediction power in recommendation tasks](http://fortune.com/2016/03/27/netflix-predicts-taste/).  