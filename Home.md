Welcome to the SparkTrials wiki!

Backlog for Group 16

US 01.01.01
    Rationale: Gives users ability to publish experiments.
        Necessary in order to have experiments for other users to experiment with
        Description is vital to give experimenters an idea as to what the experiment is about
        Region may be important to experiment, for example an owner may wish to dictate the location that the experiment is conducted at
        There are a multitide of reasons why an owner may specify a certain amount of trials be performed, so granting this feature is useful
        There is a lot of interaction between this feature and any feature that involves finding experiments, or making trials
    Estimated Story Points: 2: Home->Publish Experiment Fragment
    Risk Level: High
    Status: In Progress

US 01.02.01
    Rationale: If an owner of an experiment no longer wants that experiment to exist, they should have the capability to delete it completely
        In case owner made a mistake when creating the experiment, or they no longer need the results etc.
        Not necessary at all since US 01.03.01 exists, but is still a useful refinement of available features
        Interacts with any feature that accesses or interacts with experiments, since this feature will remove the experiment from existence
    Estimated Story Points: 5: Home->Owned Experiments->Experiment Home->Admin Home->Unpublish Experiment Confirmation Fragment
    Risk Level: Low
    Status: In Progress
    
US 01.03.01
    Rationale: If an owner is satisfied with their experiment, they should be able to end the experiment while keeping the results available
        Not vital for the app to run, but it would be very preferable to prevent new trials from being submitted while keeping the experiment results available
        Interacts with the feature of creating trials and scanning QR codes for an experiment, by blocking those features on this experiment
    Estimated Story Points: 5: Home->Owned Experiments->Experiment Home->Admin Home->End Experiment Confirmation Fragment
    Risk Level: Medium
    Status: In Progress
    
US 01.04.01
    Rationale: Users should be able to have a way for quick access to experiments, say to keep up on results or to upload trials
        This simplifies searching for experiments, which is mostly a convenience measure - not crucial at all
        Interacts with the search feature by providing an alternative, and interacts with experiments by providing quick access to them
    Estimated Story Points: 5: Home->Search Experiments->Select Experiment->Experiment Home->Subscription Confirmation Fragment
    Risk Level: Low
    Status: In Progress
    
US 01.05.01
    Rationale: Experimenters should be able to upload their results to the experiment
        This feature is fundamental for the app to work. If people cannot upload their trials then no experiments can be held
        This feature ineracts with any of the features that depend on trials such as stats, plots, geolocation etc.
    Estimated Story Points: 6: Home->Search Experiments->Select Experiment->Experiment Home->Trials Menu->Add Trial Menu
    Risk Level: High
    Status: In Progress
    
US 01.06.01
    Rationale: Providing histograms will provide easy to understand insights about the experiment
        Not vital to the functionality of the app, and info can be mostly gleaned from the descriptive statistics already provided
        Interacts with the other descriptive statistics and the trials used to collect form the histograms
    Estimated Story Points: 5: Home->Search Experiments->Select Experiment->Experiment Home->Stats
    Risk Level: Low
    Status: In Progress
    
US 01.07.01
    Rationale: Providing plots will provide easy to understand insights about the experiment
        Not vital to the functionality of the app, and info can be mostly gleaned from the descriptive statistics already provided
        Interacts with the other descriptive statistics and the trials used to collect form the plots
    Estimated Story Points: 5: Home->Search Experiments->Select Experiment->Experiment Home->Stats
    Risk Level: Low
    Status: In Progress
    
US 01.08.01
    Rationale: As an owner, one should be able to observe and potentially discount some experimenter's trials. They may want to do this
        if certain conditions are not met or the trials seem to have been conducted improperly
        This functionality is fairly important to the app since it gives owners more control over their data and prevents trolls
        Interacts with the descriptive statistics and plots when summarazing the data
    Estimated Story Points: 6: Home->Owned Experiments->Experiment Home->Admin Home->Audit Log->Experiment Details Fragment
    Risk Level: Medium
    Status: In Progress
    
US 01.09.01
    Rationale: Providing descriptive statistics is quite valuable for summarizing data, which can then be used to draw inferences
        Having some summarizing tools is quite necessary and descriptive statistics are the most easily accessible and easy to present,
        so considering that these will be the first summary tools implemented, it is pretty important that they be implemented early.
        However, it is not vital to the functionality of the app
    Estimated Story Points: 5: Home->Search Experiments->Select Experiment->Experiment Home->Stats
    Risk Level: Medium
    Status: In Progress


US 02.01.01
    Rationale: Experimenters may want to query the owner or other experimenters for clarifications on purpose of experiment or just general
        inquiries. They should be allowed to do that.
        This feature is not vital for the core functionality of the app whatsoever, but is still very handy to have. The user experience
        without this feature will be extremely degraded for users that want to participate in trials that they don't understand fully
        This interacts with the answers feature and experiments
    Estimated Story Points: 6: Home->Search Experiments->Select Experiment->Experiment Home->Forum->Make a Post
    Risk Level: Medium
    Status: In Progress
    
US 02.02.01
    Rationale: If there are questions, of course people expect answers to those questions, so people should be able to answer them
        Like questions, this feature is not vital to the app's core functionality, but it will still greatly improve some user's experience
        This interacts with the questions feature and experiments
    Estimated Story Points: 7: Home->Search Experiments->Select Experiment->Experiment Home->Forum->Question Thread->Make a post
    Risk Level: Medium
    Status: In Progress
    
US 02.03.01
    Rationale: Given that there are questions/answers, of course a user should be able to view them. Also allows users to check old questions
        to see if their own question has already been asked
        This is just as vital as questions/answers for the exact same reasons
        This interacts with questions, answers, and experiments
    Estimated Story Points: 5: Home->Search Experiments->Select Experiment->Experiment Home->Forum
    Risk Level: Medium
    Status: In Progress


US 03.01.01
    Rationale: Useful for allowing others (or oneself) to quickly create a specific kind of trial upon reaching a certain physical location
        Doesn't add any functionality, but allows experimenters a mistake-less, quick, and easy way to create a certain kind of trial,
        so it does have some value other than convenience
        Interacts with the QR reading features, uploading of trial, and experiments
    Estimated Story Points: 7: Home->Search Experiments->Select Experiment->Experiment Home->QR Menu->Generated QR Code->Print Fragment
    Risk Level: Low
    Status: In Progress
    
US 03.02.01
    Rationale: For the same reasons as 03.01.01, this is useful and only marginally important. Note that for this to 
        be of any use, it should be available from the main menu (quick access)
        Interacts with QR creation, uploading of a trial, and experiments
    Estimated Story Points: 2: Home->Scan QR Code
    Risk Level: Low
    Status: In Progress
    
US 03.03.01
    Rationale: Useful to those who wants to have the functionality offered by QR codes without using QR codes
        Given that QR codes already exist, this is features simply enriches choice which is a matter of convenience
        Interacts with barcode reading, uploading of trials, and experiments
    Estimated Story Points: Home->Search Experiments->Select Experiment->Experiment Home->QR Menu->Generated Barcode->Print Fragment
    Risk Level: Low
    Status: In Progress
    

US 04.01.01
    Rationale: Allows people to view and contact other experimenters/owners directly. Also provides a sense of identity to the user
        Allowing people to communicate with each other directly is important, so having that information available is important, albeit
        not impacting the core functionality of the app.
        Interacts with the other profile related features i.e. 04.02, 04.03
    Estimated Story Points: 2: Home->Profile Page
    Risk Level: Medium
    Status: In Progress
    
US 04.02.01
    Rationale: If name and contact information are presented, then editing/customizing it is also expected
        Since 04.01.01 depends on this feature, 04.02.01 is just as important and for the same reasons as 04.01.01
        Interacts with 04.01 and 04.03
    Estimated Story Points: Home->Profile Page->Edit Information Fragment
    Risk Level: Medium
    Status: In Progress
    
US 04.03.01
    Rationale: If profiles exist for communication between users, then of course a user should have a method available to them
        that allows them to find and access other users.
        Since 04.01.01 and 04.02.01 depend on this feature, 04.03.01 is just as important and for the same reasons
    Estimated Story Points: 3: Home->Search Experiments->Profile Page or 
                            6: Home->Search Experiments->Select Experiment->Experiment Home->Forum->Profile Page
    Risk Level: Medium
    Status: In Progress


US 05.01.01
    Rationale: If an experimenter is looking for a specific experiment, searching for a certain type of experiment etc. they can use
        the search function to minimize manual searching time.
        With the expectation of a mass amount of experiments, this feature is crucial in allowing people to find certain experiments
        Interacts with experiments
    Estimated Story Points: 2: Home->Search Experiments
    Risk Level: High
    Status: In Progress
    
US 05.02.01
    Rationale: This will aid people in finding an experiment that they want by providing some summary details of the experiment
        With the alternative being no presented information, this feature is fundamental for allowing people to find their intended experiment
        Interacts with experiments and any feature that involves selection of experiment
    Estimated Story Points: 3: Home->Search Experiments->Select Experiment
    Risk Level: High
    Status: In Progress


US 06.01.01
    Rationale: Useful if an owners wants to enforce that a user be at a specific location in order to commit a trial. This feature
        is useful for trials that can only be conducted in specific locations
        Vital in preventing invalid trials on experiments where a specific location is required. Without this feature, geo-location
        dependent experiments cannot be conducted legitimately, so implementing this feature is quite important for unlocking that kind of experiment
        Interacts with geo-location dependent experiments, warning about geo-location dependent experiments, and geo-location map
    Estimated Story Points: 2: Home->Publish Experiment
    Risk Level: High
    Status: In Progress
    
US 06.02.01
    Rationale: Given that there exist experiments that require geo-locations, the ability to supply a geo-location is needed
        This ability enables the geo-location required experiments, making this feature just as important (as important as 06.01.01)
        Also valuable for creating a map on experiments that aren't dependent on geo-location.
        Interacts with geo-location dependent experiments, warning about geo-location dependent experiments, and geo-location maps
    Estimated Story Points: 6: Home->Search Experiments->Select Experiment->Experiment Home->Trials Menu->Add Trial Menu
    Risk Level: High
    Status: In Progress
    
US 06.03.01
    Rationale: Some experimenters may not be able to share their geo-location, may not want to share their geo-location
        or may not be able to be at a required geo-location, so it is very helpful to warn experimenters of geo-location dependent experiments
        This is not important to core functionality, but does provide helpful information that may save people some time and
        prevent unintentional location sharing
    Estimated Story Points: 5: Home->Search Experiments->Select Experiment->Experiment Home->Subscription Confirmation Fragment
    Risk Level: Medium
    Status: In Progress
    
US 06.04.01
    Rationale: Useful for providing a pictorial/referential piece of information as to where a trial may be conducted
        Not necessary, since coordinates will be provided but will help with ease of access and convenience significantly.
        Interacts with the other geo-location features
    Estimated Story Points: 5: Home->Search Experiments->Select Experiment->Experiment Home->Geolocation Map
    Risk Level: Medium
    Status: In Progress

