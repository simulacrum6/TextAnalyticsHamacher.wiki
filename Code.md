#Comments on the code  

This section is intended to clarify parts about the code, which the author considers to be potentially confusing or not immerdiately apparent at first glance.

######ReaderTrain.java (Reader)  

In the data format provided by the SemEval, each line contains a sentence and (appended) information which word of that sentence was rated and what the outcome of that rating was. One sentence usually occurs in multiple lines, since multiple words in each sentence were rated.  
The reader aggregates all rated instances occuring in a single sentence under the same jCas in a line by line fashion. To achieve this, the reader's `hasNext()` method has two distinct functions:
1. Determining, whether the current line is the last of the file.  
 
     boolean hasnext = currentLine < lines.size();  

2. Extract the rating information from lines, until the following line starts with a different sentence. 
   
     if (hasnext) 
     {        	
        	documentText = getCurrentSentence();
        	
        	temp_goldAnnotation_words = new ArrayList<String>();
            temp_goldAnnotation_positions = new ArrayList<Integer>();
            temp_goldAnnotation_complexity = new ArrayList<Integer>();
            temp_goldAnnotation_complexityRatingSums = new ArrayList<Integer>();

            // Extract Gold Annotations until the next line contains a different sentence or EndOfFile is reached
        	while ( currentLine < lines.size() ) 
        	{
        		String[] annotationInfo = getAnnotationParts(currentLine);
        			// annotationInfo[0]: Rated Word
        			// annotationInfo[1]: Position of word in sentence
        			// annotationInfo[n]: Complexity Rating by Person[n]. n >=2
        	
                if (annotationInfo.length < 3) {
                    throw new IOException("Wrong Tokeninfo format: " + getAnnotationParts(currentLine));
                }
                
                // Sum complexity ratings for current word
                int complexityRatingSum = 0;   
                for (int i = 2; i < annotationInfo.length; i++) 
                {
                	if (annotationInfo[i].equals("1")) {
                		complexityRatingSum ++;
                	}
                }
                
                // Add information to buffer
                temp_goldAnnotation_words.add(annotationInfo[0]);
                temp_goldAnnotation_positions.add( Integer.parseInt( annotationInfo[1] ) );
                temp_goldAnnotation_complexityRatingSums.add(complexityRatingSum);
                temp_goldAnnotation_complexity.add( (complexityRatingSum > 0) ? 1 : 0 );
                
                // Checks if End Of Line List is reached. Otherwise loop is ended to prevent ArrayOutOfBoundsException
                if( !(currentLine+1 < lines.size()) ){
                	break;
                // Checks if next sentence is different from current sentence. loop ends, if so.
                } else if(!documentText.equals( getSentence(currentLine+1))){
                	break;
                } else {
                	// Loop continues on next line
                	currentLine ++;
                }
        }

######ReaderTrainTest.java

For some reason, it appears that CAS objects, generated in this Unit Test do only contain a single instance of each Gold Annotation, instead of the entire list.  
Checking the output in a TestPipeline (see below), suggests that the Gold Annotation Process is working as intended. A simple run of the TestPipeline shows this.  

######ReaderLogicTest.java  

Due to the aforementioned flaws of the data reader, this class was used as a simple model of the file reader's buffering algorithm. It was used to help detecting the flaws in the readers' buffering algorithm and ultimately fix it.  

######TestPipeline.java  

This component was only used to enable quick testing of different annotators functionalities. It is not part of the experiments in any way.  

######PlayGround.java  

This component was used to get a console output for all annotators, before unit test were written for new annotators. It is not part of the experiments in any way.

######CharNGramAnnotator.java  

It was originally intended to use this annotator as preprocessing for affix feature extraction. It became, however, obsolete, once DKPro TC was used.  

######SyllableCountAnnotator.java  

Another annotator that became obsolete. Primarily due to its poor performance in identifying the correct number of syllables in a word.  

***  

#Third Party Resources used in the Project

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