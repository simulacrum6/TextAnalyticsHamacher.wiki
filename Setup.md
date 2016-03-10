###Project Setup & Requirements  

There are no special requirements for this project. All necessary files are contained in the project itself. It can be run after importing the project in a _[Maven](https://maven.apache.org/)_ compatible IDE (e.g. **[Eclipse for Java Developers](http://www.eclipse.org/downloads/packages/eclipse-ide-java-ee-developers/marsr)** ) and selecting an experiment to run.  

####Project Structure  
The project has two distinct parts. **`../src/main/`** contains all packages, classes and resources necessary to run **experiments**. (Experiments are classes, doing the actual Complex Word Identification.) **`../src/test/`** contains all unit test and various other testing classes for this project.  
 
###Run Configurations  

Experiments are located in the project folder under `../src/main/java/experiments`. There are currently 5 preconfigured experiments available:  
 + **Complexity_ZeroR_CV**: Uses the _Weka_ Engine's _ZeroR (majority class) Classifier_ in a cross validation experiment.
 + **Complexity_Bayesline_CV**: Uses the _Weka_ Engine's _Naive Bayes Classifier_ in a cross validation experiment. 
 + **Complexity_J48_CV**: Uses the _Weka_ Engine's _J48 Decision Tree Classifier_ in a cross validation experiment.
 + **Complexity_RandomForest_CV**: Uses the _Weka_ Engine's _RandomForest Classifier_ in a cross validation experiment.
 + **Complexity_Comparison_CV**: Uses all of the aforementioned _Weka Classifiers_ (except _ZeroR_) in a cross validation experiment.  
 
The number of folds for these is set to 2 by default and can be adjusted, by changing the `NUM_FOLDS` value in the java file. For more advanced customisation options, please refer to the [DKPro TC User Guide]( https://zoidberg.ukp.informatik.tu-darmstadt.de/jenkins/job/DKPro%20TC%20Documentation%20(GitHub)/de.tudarmstadt.ukp.dkpro.tc%24dkpro-tc-doc/doclinks/1/).  

###Output  

Output files are stored in the project folder under **`../src/main/resources/output/`**. Each experiment has its own subfolder and generates a report for every run, located in subfolders, named with corresponding timestamps of the run.  
Confusion matrices can be found in `../Output/<EXPERIMENT_TYPE>/<TIMESTAMP>/de.tudarmstadt.ukp.dkpro.lab/repository/`. The Last set of folders contains results of individual folds of the cross validation.  

######Label Coding
+ **1**: Complex Word  
+ **0**: Non-Complex Word