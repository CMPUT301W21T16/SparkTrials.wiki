# V4
### Design Patterns
* Template Pattern: Post with subclasses Question/Answer and Trial with subclasses TrialBinomial/TrialCount/TrialIntCount/TrialMeasurement
* MVC: With the asynchronous nature of firebase, we utilized MVC with a type called MutableDataLive whenever views needed to be updated as soon as the models received the information from Firebase. We also use controllers to facilitate interaction between views and models
* Singleton: IdManager is a singleton. We need the id of the user over and over, so it makes sense to use a singleton for that
* Facade: FirebaseManager is a facade that makes interaction with firebase much cleaner and lighter. Any use of firebase goes through the FirebaseManager first.
![](https://github.com/CMPUT301W21T16/SparkTrials/blob/main/doc/Diagrams/UML-CompleteFinal.png)

# V3
![](https://github.com/CMPUT301W21T16/SparkTrials/blob/main/doc/Diagrams/UML-Complete3.png)
# V2
![](https://github.com/CMPUT301W21T16/SparkTrials/blob/main/doc/Diagrams/UML-Complete2.png)
# V1
![UMLSystem](https://user-images.githubusercontent.com/48811375/110373021-3dd0f780-800c-11eb-8c2f-ab806104a6bf.png)