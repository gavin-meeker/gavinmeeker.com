---
title: 'The Hidden Coupling of In-Repo CI/CD'
description: 'Storing deployment GH actions in an application repo couples the deployment strategy to the application versioning'
pubDate: 2026-08-24
# Optional. Renders a "Last updated on ..." line under the date.
# updatedDate: 2026-09-01
---

# GitOps Approach

We are in the process of migrating multiple services to kubernetes. We use a GitOps approach (ArgoCD) using GitHub actions. We also use trunk based developmenet where we cut a release branch to serve as a checkpoint for what is going to be released. This in turn also triggers a series of github actions that build and then subsequently deploy the service. 

The situation was, we were made aware of a critical production issue and as a result, cut a hotfix branch from the previous release branch. This is when the confusion began. (explain what the confusion was)

# The Coupling

It was confusing because we did not understand that the github action was using deprecated deployment logic. We did not understand that github executes workflows as they existing at the specific tag that was being used in the workflow. Not at `HEAD`.

The problem: housing CI/CD definitions in the same repository as application code. (bad smell) Why this is bad is because it couples infra to the application's version history, which makes no sense. This is also bad because this means as infra changes, you cannot deploy older versions of code as the actions that can be used to deploy them are stuck at thier old versions. This means that branching application code uninteionally branches deployment architecture. 

# The Decoupling

As a suggestion, I think it would be better to have decouple the deployment pipeline into its own repo using a `workflow_call`. That way consumers just call a deployment, rather than defining it itself.
