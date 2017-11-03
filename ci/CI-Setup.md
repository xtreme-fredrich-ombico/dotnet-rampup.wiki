**Git initial tag:** [ci-build-test-start](https://github.com/xtreme-fredrich-ombico/dotnet-rampup/tree/dotnet-build-test-start)

In this section, we'll make a Concourse pipeline to test our app. If you have not deployed Concourse locally to  http://192.168.100.4:8080, follow the instructions on [[Deploy Concourse]].

First, make a `ci` directory in **NotesApp**. Create a `pipeline.yml` file with the contents below:
```yml
---
resources:
- name: repo
  type: git
  source:
    uri: {{github-repository}}
    branch: master
    private_key: {{github-private-key}}

jobs:
- name: test
  plan:
  - get: repo
    trigger: true
  - task: test
    file: repo/NotesApp/ci/test.yml
```

This pipeline will have one job, to test our app. It will trigger on changes to the git repo where the code is hosted. It executes a task using a `test.yml`, described below:
```yml
platform: linux

image_resource:
  type: docker-image
  source:
    repository: microsoft/dotnet

inputs:
  - name: repo

run:
  path: bash
  args:
  - -exc
  - |
    cd repo/NotesApp.Tests
    dotnet restore
    dotnet test
```
The task runs on a microsoft/dotnet docker image where it goes the tests directory, restores the dependencies, and runs tests.

Add a `variables.yml` file to hold our variables for `{{github-repository}}` and `{{github-private-key}}`. It should look like:
```yml
github-repository: # set repo here
github-private-key: |
  -----BEGIN RSA PRIVATE KEY-----
  # private key
  -----END RSA PRIVATE KEY-----

```

You can use this project's github, `git@github.com:xtreme-fredrich-ombico/dotnet-rampup.git`, for the `github-repository` field if you do not have a repo for your project. 

The `variables.yml` file should not be committed to source control. Open the `.gitignore` and add an entry to ignore the file: 
```yml, but not actually
...
# Concourse pipeline variables
variables.yml
```

Push up the code since the pipeline will need to reference the `test.yml` inside the `ci` directory.

Now using the `fly` cli from the `NotesApp` directory, deploy the pipeline:

```
fly -t ci set-pipeline -p pipeline -c ci/pipeline.yml -l ci/variables.yml
```
This creates a pipeline called `pipeline` using the configuration at `ci/pipeline.yml` and loads variables from `ci/variables.yml` Unpause the pipeline to start it.

<details>
  <summary>Your pipeline should look like this:</summary>
  <a href="https://github.com/xtreme-fredrich-ombico/dotnet-rampup/wiki/ci/ci-pipeline-test.png">
    <img src="https://github.com/xtreme-fredrich-ombico/dotnet-rampup/wiki/ci/ci-pipeline-test.png" />
  </a>
</details>

You can alternatively have the credentials pulled from your private key file by following the instructions [here](https://concourse.ci/fly-set-pipeline.html).

####

Next up, we'll look into deploying this on Cloud Foundry.

**Git tag:**  [ci-deploy-cf-start](https://github.com/xtreme-fredrich-ombico/dotnet-rampup/tree/ci-deploy-cf-start)

**Up next:** [[CF Deployment]]