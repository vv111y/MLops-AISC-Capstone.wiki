# Capstone TODOs 
## Project Global Scope Tasks

1.  tag and track everything
    -   (insert refs) [Willy]
    -   <https://aws.amazon.com/answers/account-management/aws-tagging-strategies/>
    -   <https://cloudacademy.com/blog/what-are-best-practices-for-tagging-aws-resources/>
    
    -   tag: code, datafiles, buckets, pipeline parts,
2.  logger module within all python code
    
        import logging
        
        # start logger
        
        # send notice to logger like you would a print statement
3.  Git Branching
    -   create a new feature branch for your work.
    -   submmit PR to master when done
4.  record and analyze metrics
5.  Best Practices
    -   Hosseins best practices list


## Github Setup

- [x] OAuth Token  
- [c] Contributor Permissions  


## Model Repository Setup

-   [ ] proper file tree, including standard file locations
-   [ ] proper branching
    -   [c] protect master branch
    -   [c] create dev branch
-   [ ] requirements file


## Pipeline Repository Setup

-   [x] proper file tree, including standard file locations
-   [x] proper branching
    -   [c] protect master branch
    -   [c] create dev branch
-   [x] requirements file


## Pipeline Repository Work (core of the project)


### Template File non Resource sections (in pipeline.yaml)

-   Template File Header
    -   [ ] Version
    -   [ ] Description
    -   [ ] Proper project parameters/variables handling (meta, parameters, mapping sections)
        -   [ ] AWS account credentials
        -   [ ] github credentials
        -   [ ] repository information
        -   [ ] S3 stores info


#### S3 Storage Buckets Setup (Resources section)


##### Data Bucket

-   [ ] add S3 resource in template
-   [ ] setup data uploading ability


##### Model/Build Artifacts Bucket

-   [ ] add S3 resource in template


##### Pipeline Artifacts Bucket

-   [ ] write template code
-   [ ] add S3 resource in template


#### IAM Role Setup (Resources section)

-   [ ] S3 permissions
-   [ ] cloudformation permissions
-   [ ] codepipeline permissions
-   [ ] codebuild permissions


#### CodePipeline (Resources section)


##### build stage (Resources section)

-   Tests

    -   [ ] add steps to CodeBuild in template
        -   [ ] data sanity check
        -   [ ] requirements.txt check

-   unit testing

    -   [ ] add step to CodeBuild in template
    -   [ ] write source code


##### train (Resources section)

-   train stage
-   HP tuning


### Sagemaker Model  (Resources section)

-   (whats needed?)


### lambda/step functions (Resources section)

-   [ ] where and why?

##### docker build  (Resources section)

-   [ ] (where does dockerfile go?) managed container
-   custom, make sure it is reproducible, likely version specific
-   model selection (from tuning job)
-   testing?


### endpoint deploy stage (Resources section)

-   [ ] require manual acceptance
-   [ ] howto adjust traffic flow overtime?
-   ? blue/green ProductionVariants setup


### monitoring

-   New Data:
    -   [ ] upload ability
    -   [ ] trigger
    -   [ ] rebuild
-   [ ] other telemetry triggers 


## Triggers

### PR to master - staging with manual acceptance

-   PR to master initiates deploy stage of pipeline
-   ? commits to other branches causes some build/test pipeline?
    -   create some ability for user to tag a branch for doing above, otherwise branch commits are ignored. This way, someone can work lightly on their branch without inducing involved pipeline
    -   or somehow manually inducing early stage of pipeline
    -   Hossien suggested a develop branch

### new data into data bucket

### telemetry 

