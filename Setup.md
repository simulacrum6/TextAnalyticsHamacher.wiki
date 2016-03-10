###Setup & Requirements



**Note:** In order to run the project, you need to import it in **[Eclipse for Java Developers](http://www.eclipse.org/downloads/packages/eclipse-ide-java-ee-developers/marsr)**.

###Run Configurations  

The experiments are located in the project folder under `../src/main/java/experiments`. There are currently two experiments available:  
 + **ComplexityClassificationBaseline**: Uses the _Weka_ Engine's _ZeroR (majority class) Classifier_ in a cross validation experiment.
 + **ComplexityClassification**: Uses the _Weka_ Engine's _Naive Bayes Classifier_ in a cross validation experiment.   
 
The number of folds for these is set to 2 by default and can be adjusted, by changing the `NUM_FOLDS` value in the java file.

###Output  

Output files are stored in the project folder under `../src/main/resources/experiments/Output/`. Each experiment has its own subfolder and generates a report for every run, located in subfolders, named with corresponding timestamps of the run.  
Confusion matrices can be found in `../Output/<EXPERIMENT_TYPE>/<TIMESTAMP>/de.tudarmstadt.ukp.dkpro.lab/repository/`. The Last set of folders contains results of individual folds of the cross validation.  

######Label Coding
+ **1**: Complex Word  
+ **0**: Non-Complex Word