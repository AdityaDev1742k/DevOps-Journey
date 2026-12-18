# AWS CI/CD Pipeline: Bitbucket → CodeBuild → Elastic Beanstalk

A fully automated CI/CD pipeline on AWS for the **vProfile** Java web application. A push to the source repository triggers a build and then a deployment to a live Elastic Beanstalk environment, with no manual steps.

## Architecture

```
Bitbucket ──► AWS CodeBuild ──► AWS Elastic Beanstalk ──► Amazon RDS
   (source)      (build)             (deploy)               (database)
└──────────────── orchestrated by AWS CodePipeline ───────────────┘
```

![Architecture](screenshots/01-architecture.png)

| Stage  | Service                 | Resource name        |
|--------|-------------------------|----------------------|
| Source | Bitbucket (via AWS CodeConnections) | – |
| Build  | AWS CodeBuild           | `vproappbuild`       |
| Deploy | AWS Elastic Beanstalk   | `Vprofile-prod11`    |
| Orchestration | AWS CodePipeline | `vprocicdpipeline`   |
| Database | Amazon RDS            | – |

**Region:** us-east-1
**Runtime:** Tomcat 10 with Corretto 21 on 64-bit Amazon Linux 2023

## How it works

1. A commit is pushed to Bitbucket.
2. CodePipeline detects the change and starts an execution.
3. CodeBuild pulls the source, runs the phases defined in `buildspec.yml` (install, pre-build, build, post-build) and uploads the build artifact.
4. CodePipeline passes the artifact to Elastic Beanstalk, which deploys the new application version to the running EC2 instances.
5. The application connects to the RDS database.

## Results

**CodeBuild:** all phases succeeded (build #7, about 1 minute).
![CodeBuild history](screenshots/02-codebuild-history.png)
![CodeBuild phases](screenshots/03-codebuild-phases.png)

**CodePipeline:** Source, Build and Deploy all green.
![Pipeline](screenshots/05-pipeline-success.png)

**Elastic Beanstalk:** environment health `Ok`, running the version built by CodePipeline.
![Beanstalk](screenshots/06-beanstalk-environment.png)

## Troubleshooting notes

The first six CodeBuild runs failed before build #7 succeeded, and the first pipeline Deploy stage failed before a re-release passed.

- **Build failures (runs 1–6):** The builds failed because of a Maven version problem. I fixed it by pinning a specific Maven version (`<version>`) in the build configuration, after which build #7 succeeded.
- **Deploy failure:** The Elastic Beanstalk load balancer endpoint returned an internal server error, and the target groups showed as unhealthy. I traced the cause to the artifact name produced by the build. I fixed it by setting the artifact name explicitly in `buildspec.yml` (`<artifact name>`), then re-released the change. The target groups turned healthy and the deployment succeeded.

## What I learned

- _how artifacts pass between CodeBuild and Elastic Beanstalk_
- _IAM roles/permissions each service needed_
- _how security groups connect Beanstalk and RDS_

## Cleanup

To avoid ongoing charges, terminate the Beanstalk environment, delete the RDS instance, and delete the pipeline and build project when finished.

## Tech stack

AWS CodePipeline · AWS CodeBuild · AWS Elastic Beanstalk · Amazon RDS · Bitbucket · Java / Maven · Tomcat
