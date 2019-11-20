See [[TODO]] page on the right for the main todo list  
See [[TemplateGuide]] on how to write template sections   
See [[aws_study_notes]] for study notes  
See [[bestpractices]] for recommendations given in the workshop lectures.  

# Requirements/Goals From Captsone 

## Experiment Reproducibility

should be trackable and reproducible

-   ID's for tracking
    -   Everywhere we can put a tag we should do so
        -   Code
        -   data
        -   environment?
        -   S3 assets
    -   guides on how to tag in aws. We still have to decide on a convention: 
        -   <https://aws.amazon.com/answers/account-management/aws-tagging-strategies/>
        -   <https://cloudacademy.com/blog/what-are-best-practices-for-tagging-aws-resources/>
-   any special needs for reproducing?
    -   random seed
    -   save optimal hyperparameters


## Proper CI/CD Pipeline


### tests

-   for training and inference codes
-   for both ci and cd pipelines
-   this includes test for:
    -   integration test
    -   data quality tests


### Deployment of the containerized model as part of CD pipeline in a container orchestration engine.

-   Option 1 : sagemakre deploy()
    -   easiest, auto deploy
-   howto do more with endpoint, not just deploy()
-   AWS gateway (optional stretch goal)


## Containerization of the model into a model store 


## Proper logging and monitoring strategy: 


### Writing meaningful metric tracking from the model in production such as:

-   Latency
-   Accuracy
-   Data drift
-   Q telemetry info


### Using a monitoring tool to track the logs and trigger events based on the logs. 

-   track the logs
-   trigger events based on the logs
-   Perform certain actions based on the triggered events such as:
    -   Retraining the model using AutoML.
    -   Sending notification to the operations or data science team

