##Comments on the code  

This section is intended to clarify parts about the code, which the author considers to be potentially confusing or not immerdiately apparent at first glance.

#####File Reader (ReaderTrain.java)  



#####ReaderLogicTest.java  

Due to the aforementioned flaws of the rata reader, this class was used as a simple model of the file reader's buffering algorithm. It was used to help detecting the flaws in the readers' buffering algorithm and ultimately fix it.

#####TestPipeline.java  

This component was only used to be able to quickly test the functionalities of different Annotators. It is not part of the experiments in any way.  

#####PlayGround.java  

This component was used to get a console output for all annotators, before unit test were written for new annotators. It is not part of the experiments in any way.

#####CharNGramAnnotator.java  

It was originally intended to use this annotator as preprocessing for affix feature extraction. It became, however, obsolete, once DKPro TC was used.  

#####SyllableCountAnnotator.java  

Another annotator that became obsolete. Primarily due to its poor performance in identifying the correct number of syllables in a word.


Part of the experiments

***  

##Third Party Resources

###Frameworks

+ _[Apache Uima](https://uima.apache.org/)_
+ _[DKPro Core](https://dkpro.github.io/dkpro-core/)_
+ _[DKPro Lab](https://dkpro.github.io/dkpro-lab/)_
+ _[DKPro TC](https://dkpro.github.io/dkpro-tc/)_

###Language Proccessing Algorithms  

####Preprocessing 

+ [StanfordLemmatiser](https://github.com/dkpro/dkpro-core/blob/master/dkpro-core-stanfordnlp-gpl/src/main/java/de/tudarmstadt/ukp/dkpro/core/stanfordnlp/StanfordPosTagger.java)
+ [StanfordPosTagger](https://github.com/dkpro/dkpro-core/blob/master/dkpro-core-stanfordnlp-gpl/src/main/java/de/tudarmstadt/ukp/dkpro/core/stanfordnlp/StanfordPosTagger.java)  
####Feature Extraction

+ [Number of Characters Feature Extractor](https://github.com/dkpro/dkpro-tc/blob/master/dkpro-tc-features/src/main/java/de/tudarmstadt/ukp/dkpro/tc/features/length/NrOfCharsUFE.java)
+ [Lucene Character NGram Feature Extractor](https://github.com/dkpro/dkpro-tc/blob/master/dkpro-tc-features-ngram/src/main/java/de/tudarmstadt/ukp/dkpro/tc/features/ngram/LuceneCharacterNGramUFE.java)
+ [Latin Word Origin Feature Extractor](https://github.com/dkpro/dkpro-tc/blob/master/dkpro-tc-features-readability/src/main/java/de/tudarmstadt/ukp/dkpro/tc/features/wordDifficulty/IsLatinWordUFE.java)
+ [Word Inflection Feature Extractor](https://github.com/dkpro/dkpro-tc/blob/master/dkpro-tc-features-readability/src/main/java/de/tudarmstadt/ukp/dkpro/tc/features/wordDifficulty/IsInflectedWordUFE.java)

###Resources  

+ [5k Word Frequency List](http://www.wordfrequency.info/)
+ [SUBTLEX US Word Frequency List](http://subtlexus.lexique.org/)

 
