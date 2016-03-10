##Data  

The date used for the experiments were provided by SemEval and defined as follows:  
> The training set will be composed of 2,237 instances [...] [It] is composed by the judgments of 20 distinct annotators over a set of 200 sentences. [...]  In the training set, a word is considered to be complex if at least one of the 20 annotators judged them so. [[src](http://alt.qcri.org/semeval2016/task11/index.php?id=participate)]

Click [here](https://github.com/simulacrum6/TextAnalyticsHamacher/blob/master/de.unidue.langtech.teaching.pp.example/src/main/resources/inputfiles/cwi_training_allannotations.txt) to take a closer look at the data and its formatting convention.


***

##Performance  
To evaluate the tools's performance, the measures Accuracy, Precision & Recall and F-Measure were calculated on different configurations. In the following, evaluation results will be summarised. The actual data can be accesssed [here](https://onedrive.live.com/redir?resid=972762A705C2340C!61988&authkey=!AEURQ_azk0TaL-k&ithint=file%2cxlsx).  

Generally speaking, classification performance is rather poor.  



####Experiment Setup  
Both experiments used the same parameter space, to keep them comparable and only differed in the classifier used. The following parameters were used:  
> **ExperimentType**: Cross Validation  
**Number of Folds**: 2  
**Labeling Mode**: Single Label  
**Feature Mode**: Unit    
>   
> **Mandatory Preprocessing**: Tokenisation, Lemmatisation, POSTagging, (lookup based) Frequency Tagging  
> **Features Extracted**: Word Length (in characters), POS, Character NGrams (min:2, max:4), origin Language(Latin), Inflection

Regarding the number of folds, 2 seemed to yield best results. Every increase in folds lowered the quality of performance with diminishing returns.
 
#####ZeroR Classification  

As mentionied before, the _ZeroR_ Algorithm has proven to be unuseful in complex word identification. This should come at no surprise, as complex words are less frequently used than non-complex ones. Moreover, no insights can be gained as to which factors influence word difficulty.  
The results serve as a good example for the potentially misleading nature of classifiers' Accuracy Rating. Despite its acceptable accuracy, _ZeroR_ is entirely unsuited for complex word identification.  

![Confusion Matrix ZeroR](http://i.imgur.com/1r8cZRg.jpg)  
> Accuracy = 73,60%  
Precision = 0%   
Recall = 0%  
F-Measure = 0,0  

#####Naive Bayes  

> **Feature Extractors**: Word Length (in characters), Word Frequency (absolute occurences)
> **Preprocessing**: Lemmatisation (StanfordLemmatizer)

Metrics are slightly better for the Naive Bayes classifier. Recall, potentially the most important metric, is very low, though. 

![Confusion Matrix Naive Bayes](http://i.imgur.com/uwIVZT4.jpg)  
> Accuracy = 70,69%  
Precision = 30,00%  
Recall = 8,3%  
F-Measure = 0,13  