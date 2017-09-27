**Git initial tag:** [ci-deploy-cf-start](https://github.com/xtreme-fredrich-ombico/dotnet-rampup/tree/ci-deploy-cf-start)

In this section, we'll update the pipeline to deploy to our local instance of PCF Dev. If you have not installed it, follow the instructions [[here|PCF Dev]].

First, update the `pipeline.yml` file with the following:
```yml
---
resources:
- name: repo
  type: git
  source:
    uri: {{github-repository}}
    branch: master
    private_key: {{github-private-key}}

- name: deploy
  type: cf
  source:
    api: api.local.pcfdev.io
    username: admin
    password: admin
    organization: pcfdev-org
    space: pcfdev-space
    skip_cert_check: true

jobs:
- name: test
  plan:
  - get: repo
    trigger: true
  - task: test
    file: repo/NotesApp/ci/test.yml
  - task: build
    file: repo/NotesApp/ci/build.yml
  - put: deploy
    params:
      manifest: repo/NotesApp/ci/manifest.yml
      path: ./build-output/publish
```

A new resource, called `deploy`, has been added. It is a [cf resource](https://github.com/concourse/cf-resource) configured with the api, username, password, organization, and space that was displayed when setting up PCF Dev. You can display it again by running `cf login`. Also note that `skip_cert_check` is set to `true`. This is because we're running PCF Dev locally without a cert. For production, remove this line.

Two tasks have been added: `build`, and `deploy`. In the `build` step, we'll run the `build.yml`:
```yml
platform: linux

image_resource:
  type: docker-image
  source:
    repository: microsoft/dotnet

inputs:
  - name: repo

outputs:
  - name: build-output

run:
  path: bash
  args:
  - -exc
  - |
    cd repo/NotesApp
    dotnet restore
    dotnet publish
    cp -r bin/Debug/netcoreapp2.0/publish  ../../build-output
```

Here we restore the dependencies, publish the app to generate a binary, and copy that over the `build-output` directory. This is used in the `path` param of the `deploy` resource. The `manifest.yml` describes the config for cf:
```yml
---
applications:
- name: notes 
  host: notes
  buildpack: https://github.com/cloudfoundry/dotnet-core-buildpack.git
```

A custom .NET buildpack is used in this case.

Update the pipeline with `fly`:
```
fly -t ci set-pipeline -p pipeline -c ci/pipeline.yml -l ci/variables.yml
```

Then push up the changes to GitHub.

<details>
  <summary>Your pipeline should look like this:</summary>
  <a href="https://github.com/xtreme-fredrich-ombico/dotnet-rampup/wiki/ci/ci-pipeline-deploy.png">
    <img src="https://github.com/xtreme-fredrich-ombico/dotnet-rampup/wiki/ci/ci-pipeline-deploy.png" />
  </a>
</details>

####

Use postman to make an api call to http://notes.local.pcfdev.io/api/notes. Instead of an HTTP 200, we get an HTTP 500. That indicates the app was deployed but is encountering an issue. Get the recent logs with:
```
cf logs notes --recent
```

You should see:
```
MySql.Data.MySqlClient.MySqlException (0x80004005): Unable to connect to any of the specified MySQL hosts.
```

We need to update our hosted app, since it can't talk to our mysql db. 

**Git tag:** [ci-db-config](https://github.com/xtreme-fredrich-ombico/dotnet-rampup/tree/ci-db-config)

**Up next:** [[Connect to a DB on CF]]