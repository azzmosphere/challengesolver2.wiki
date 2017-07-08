# Challenge Solver 2

Challenge Solver 2 is a re-write of PGProg, with the intention of separating the challenges from the base code, and fixes up the various code smells introduced by the first version.

The two programs are conceptionally the same, however there in this version I hope to achieve a better separation of concerns and pay more attention to Single Responsibility Principle.

In order to achieve the program is divided into three distinct sections, 

* The view;
* The framework; and
* the challenges JAR.

# Framework
The packages are divided up as follows:

## au.azzmosphere.csolver2.controlers

Responsible for providing RESTFul interfaces to challenges.  The interfaces available are:

### [ROOT]/list

list all categories

### [ROOT]/list/{categoryId}

Retrieve a list of challenges that belong with category with the categoryId of {categoryId}

### [ROOT]/view/{categoryId}/{challengeId}

Retrieve the attributes required to create a view for the challenge with ChallengeID of {challengeID} within category {categoryId}

### [ROOT]/process/{categroryId}/{challengeId}

process the request that matches JSON Schema

`{`
    `"data" : "string"`
`}`


## au.azzmosphere.csolver.processors

Processor for running a challenge.

## au.azzmosphere.csolver.config

Configures each challenge.
